## VanillaBP Business Cockpit adapter for the Process-Engine-API

This adapter is what lets the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
show the user tasks and the business cases of an application whose workflows run through the
BPMS-agnostic [Process-Engine-API](https://github.com/bpm-crafters/process-engine-api). It is an
extension of [VanillaBP](https://www.vanillabp.io) Version 2, not a BPMS adapter: the engine belongs to
the [VanillaBP Process-Engine-API adapter](https://github.com/vanillabp/process-engine-api-adapter), and
what this artifact adds is a pair of ears. It listens to what the engine delivers, asks your application
what a task or a case is about, and hands the result to the cockpit server.

Everything which is the same whichever engine you run on belongs to the cockpit itself: the transports to
the cockpit server, the `@UserTaskDetailsProvider` and `@WorkflowDetailsProvider` methods, the templates
the titles are rendered from. All of it is documented in the
[Business Cockpit wiki](https://github.com/vanillabp/business-cockpit/wiki). Read that first. This wiki
adds what a user of the Process-Engine-API half has to know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, and what has to be there already.
1. [Configuration](Configuration)<br>
   Every key the cockpit reads, and the one this half adds.
1. [How a user task reaches the cockpit](#how-a-user-task-reaches-the-cockpit)<br>
   Why nothing is written into your BPMN, and what has to hand this extension a task.
1. [What the cockpit shows, and what it cannot](#what-the-cockpit-shows-and-what-it-cannot)<br>
   The answers this BPMS can give, and the ones it cannot.

## Getting started

Your application already runs on VanillaBP 2 with the Process-Engine-API adapter and already has an
outbox store. Everything the cockpit observes is written into that store first and sent afterwards, so
nothing is lost when the cockpit server is down.

### Spring Boot

One dependency; it pulls in the platform-neutral half of the cockpit extension:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-process-engine-api-adapter-spring-boot</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### Quarkus

Both halves are Quarkus extensions, so both are added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>extensions-commons-quarkus</artifactId>
  <version>0.4.1-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-process-engine-api-adapter-quarkus</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### The smallest configuration which works

Where the cockpit server is, and what the cockpit has to know about your workflow module:

```yaml
vanillabp:
  extensions:
    business-cockpit:
      rest:
        base-url: http://localhost:8080
  workflow-modules:
    taxi-ride:
      extensions:
        business-cockpit:
          workflow-module-uri: http://localhost:8081/taxi-ride
          ui-uri-type: WEBPACK_MF_REACT
          ui-uri-path: /remoteEntry.js
          i18n-languages: en
          bpmn-description-language: en
```

A workflow module which configures none of these keys is left out of everything the cockpit does, and a
module which configures some of them is told at startup which one is still missing.

## How a user task reaches the cockpit

Nothing of this extension appears in your BPMN files. On Camunda 7 the cockpit installs task listeners in
the engine and on Camunda 8 it relies on the engine's own task listener jobs; the Process-Engine-API has
neither, and it needs neither: a workflow application learns about a user task because it subscribed for
one, and the task arrives with the payload the subscription asked for. So there is no listener type to
look for in a diagram, and a model your author wrote is deployed the way it was written.

What the API does not have is a second seat at that subscription. A delivered task goes to exactly one
subscriber - the engine picks the first subscription matching a task and remembers it as the one active
for that task - so this extension must not subscribe next to the workflow application: it would take the
task away from the very code which is supposed to work on it.

The extension therefore offers a bean, `io.vanillabp.cockpit.pea.PeaUserTaskObserver`, with two methods:
one for a task the engine delivered and one for a task which is gone. **Today nothing calls it
automatically.** The VanillaBP Process-Engine-API adapter would have to compose the cockpit's handler
into the subscriptions it already opens, which is entry 1 of `GAPS.md` in
[this adapter's repository](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter).
Until it does, your application says at every startup that no user task will appear in the cockpit, and
an application which observes user tasks itself can inject that bean and call it.

Calling it yourself is a stopgap. Once the adapter offers the seam, the bean and this instruction go,
and every delivery reaches the cockpit without your application doing anything, so whatever you write to
call it today is written to be deleted.

Everything after that call is done: the task is turned into the identifiers the cockpit addresses it by,
the entry is written into your outbox, and while it is dispatched your `@UserTaskDetailsProvider` method
runs on the workflow aggregate and decides what the cockpit shows.

```mermaid
sequenceDiagram
    participant E as Process-Engine-API
    participant S as The adapter's subscription
    participant X as PeaUserTaskObserver
    participant O as Outbox
    participant D as Outbox dispatcher
    participant A as Your details provider
    participant C as Cockpit server
    E->>S: user task delivered, with its payload
    S-->>X: today: nothing (GAPS.md, entry 1)
    X->>O: one entry, in a transaction of its own
    D->>X: what did the delivery say?
    D->>A: enrich it
    A-->>D: details, aggregate saved
    D->>C: report
```

The dashed arrow is the one which is missing. Everything else runs, and the tests of this repository
drive the observer the way the adapter would.

What the dispatch reads is what arrived with the delivery, kept in memory on the node which got it. Every
other BPMS is asked again at that moment; this one cannot be asked at all, which is why a node which
restarts in between reports the task without its details and says so in the log.

## What the cockpit shows, and what it cannot

A user task the extension is given appears in the cockpit with what the engine said about it - the
assignee, the candidate users and groups, the due and follow-up dates, the variables the subscription
asked for - plus the name the modeller gave the task and the process, plus whatever your details provider
returns. When the engine delivers the task again because something about it changed, the cockpit is told
it changed. When the task is gone, the cockpit is told it was completed, or cancelled where the engine says
the task was withdrawn.

What it cannot do follows from what the Process-Engine-API is: a delivery API, not a query API.

| What you may expect | What happens |
|---|---|
| A business case appears when it starts | It appears with the first user task delivered for it; a workflow without user tasks never appears |
| A finished case leaves the cockpit's list of open cases | It does not: nothing reports the end of a workflow |
| A withdrawn task is distinguishable from a finished one | Only where the engine names a reason, and no reason reaches the extension today; a task which is gone is reported as completed |
| A restart does not lose anything | A user task delivered before the restart is reported without its details, and the log says so |
| A business case is created in the cockpit once | Once, until so many newer cases passed through the node that this one was pushed out of its memory |
| `aggregateChanged` updates every case of the aggregate | It updates the cases whose user tasks this node was given; where it knows none, the log says so once per case |
| `getUserTask` reads a task from the engine | It reads what the delivery said, and answers nothing once the task is gone |
| A `@TaskParam` of a details provider is filled | Only where the same variable is read by a `@WorkflowTask` method of the module, unless the adapter is configured with `fetch-variables: all` |
| Two Process-Engine-API engines can be migrated between | Not yet: the adapter allows one adapter id of this type |

Each of these has an entry in `GAPS.md` of
[this adapter's repository](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter),
with what the API offers today and what would close it. That file is the basis of the conversation with
the Process-Engine-API team, and it is the honest answer to "why does my cockpit not show this": the
cockpit asks a question this engine API cannot answer yet.
