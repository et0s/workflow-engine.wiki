# Configuration

## Concepts
* Workflow
* Process
* Service
    * System
    * Human
* Condition
* Message

## Workflow Definition

A workflow is a set of structured folders and source files with a single configuration file as an entry point.
The __workflow.conf__ file exposes a set of processes that define the whole application.

## Registration

When loading a workflow configuration for the first time the engine generates a unique identifier file __persistance.conf__ where all engine specific settings are stored, this file should not be edited by the user.
Use that identifier to validate if the workflow is already deployed on the environment.

# Run-time

## Concepts
* Instance
* Task
* Event

## Event Manager

The event manager drives the whole application, it's the only central point of the application that is used to move the instance through the different services.

### Supported Events

* Create Instance
* Run Task
* Move Token

## Tasks

### System Task

A system task represents a module of functionality that runs atomically, in the sense that it either runs successfully until the end or it needs to be restarted from the beginning. A system task is queued in the event manager and processed from start to end by a queue worker.

### Human Task

A human task represents a task whose functionality is driven by external events.A human task as an API that is used by external systems to report actions performed by human interventions.

* Actions Allowed:
    * Claim Task
    * Postpone Task
    * Submit Task

## Persistence

Persist only run-time context.
Do not persist any configuration except for workflow registration.
