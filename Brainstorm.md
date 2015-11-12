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

All tasks, regardless of being Human or System Tasks, have the same life cycle. They are created by the engine in the 'created' state, and then can have the following actions:

* __Run Task__: this will claim and mark the task status as 'running' and will return the task context data
* __Postpone Task__: this will mark the task status as 'postponed', and will save the task context data
* __Complete Task__: this will mark the task status as 'completed', and will save the task context data. The engine will then move the flow via the normal output route
* __Raise Exception__: this will mark the task status as 'completed', and will save the task context data. The engine will then move the flow via the exception route

### System Task

A system task represents a module of functionality that runs atomically, in the sense that it either runs successfully until the end or it needs to be restarted from the beginning. After it is created, a message will be queued in the event manager by the engine, so that it is processed by the queue worked whenever possible.

### Human Task

A human task represents a task whose functionality is driven by external events. A human task will expose the allowed methods via a REST API, so that external systems can perform actions on the task

## Persistence

Persist only run-time context.
Do not persist any configuration except for workflow registration.