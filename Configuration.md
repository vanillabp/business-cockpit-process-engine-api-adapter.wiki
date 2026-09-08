This page names every key the Business Cockpit reads in an application whose workflows run through the
Process-Engine-API. There is no version-1 table: the Business Cockpit supported Camunda 7 and Camunda 8 in
Version 1, and this integration is new with Version 2.

1. [Where the keys live](#where-the-keys-live)<br>
   The two sections an extension is configured in, and which of them wins.
1. [Where the reports go](#where-the-reports-go)<br>
   The cockpit server's address, or the Kafka brokers, and the templates.
1. [What a workflow module tells the cockpit](#what-a-workflow-module-tells-the-cockpit)<br>
   Where the module answers, how its forms are served and in which languages it reports.
1. [The one key of this half](#the-one-key-of-this-half)<br>
   How many delivered user tasks a node remembers, and why it has to remember any.
1. [What the engine adapter is configured with](#what-the-engine-adapter-is-configured-with)<br>
   The two keys of the Process-Engine-API adapter which change what the cockpit sees.

## Where the keys live

Every key the Business Cockpit reads lives below the two locations VanillaBP reserves for an extension:

```
vanillabp.extensions.business-cockpit.<key>
vanillabp.workflow-modules.<moduleId>.extensions.business-cockpit.<key>
```

A workflow module's value wins per key, and the module keeps whatever the global section says about the
rest, so a setting which is the same everywhere is written once at the top.

## Where the reports go

Exactly one transport is configured. Neither of them, or both, ends the boot with a message naming the
keys of both.

| Key | What it is |
|---|---|
| `rest.base-url` | The address of the cockpit server's BPMS API, and with it the choice of the REST transport |
| `rest.username` | The user of the basic authentication the server expects, where it expects one |
| `rest.password` | The password belonging to it |
| `kafka.bootstrap-servers` | The brokers, and with them the choice of the Kafka transport |
| `kafka.topics.user-task` | The topic user-task reports go to |
| `kafka.topics.workflow` | The topic workflow reports go to |
| `kafka.topics.workflow-module` | The topic a workflow module registers itself on |
| `kafka.properties.<name>` | Any further producer setting, handed to the client unchanged |
| `template-loader-path` | The directory the title templates are loaded from |

## What a workflow module tells the cockpit

These are usually written per workflow module, because that is what they are about.

| Key | What it is |
|---|---|
| `workflow-module-uri` | Where the module answers the cockpit's provider APIs |
| `ui-uri-type` | `EXTERNAL` or `WEBPACK_MF_REACT` |
| `ui-uri-path` | Where the module's forms are served from |
| `i18n-languages` | The languages titles are reported in, comma separated |
| `bpmn-description-language` | The language the names in the BPMN files are written in; mandatory without templates |
| `group-hierarchy.<group>` | Which groups a group stands for, comma separated |
| `template-path` | The segment this module contributes to the template lookup path |

A gap is reported at startup, and every gap of the application is reported in one boot, each line naming
the key which fixes it.

## The one key of this half

| Key | Default | What it is |
|---|---|---|
| `process-engine-api.remembered-user-tasks` | `1000` | How many delivered user tasks one node keeps in memory |

It is read from the global section only, because what it sizes is one memory per node and shared by every
workflow module; a value per module would promise a division which does not exist. Writing it below a
workflow module ends the boot with a message naming the key which works, and so does a value which is not
a positive number.

Why a node has to remember anything: every other BPMS reads the current state of a task while the report
is being dispatched, seconds after the event. The Process-Engine-API has no task query and no history, so
what arrived with the delivery is all there is, and it is kept until the task is gone. A node which
restarts in between reports the task without its details.

## What the engine adapter is configured with

Two keys of the
[VanillaBP Process-Engine-API adapter](https://github.com/vanillabp/process-engine-api-adapter/wiki)
change what the cockpit gets to see:

| Key | What it changes |
|---|---|
| `vanillabp.adapters.<id>.name-clash-avoidance` | `none` or `use-prefix`; the cockpit reports the plain identifiers either way, because it asks VanillaBP what a prefixed one was called |
| `vanillabp.adapters.<id>.fetch-variables` | `derived` asks the engine for the variables the `@WorkflowTask` methods need, `all` for everything the instance holds. A `@TaskParam` of a details provider is filled only by what the subscription asked for |

`by-adapter`, the platform's default, is refused at startup by the adapter itself: the Process-Engine-API
has no tenants to keep workflow modules apart with. Choose `none` or `use-prefix`.
