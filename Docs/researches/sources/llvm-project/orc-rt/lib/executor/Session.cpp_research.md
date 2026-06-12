# Research: sources/llvm-project/orc-rt/lib/executor/Session.cpp

## Purpose
Implements ORC-RT session lifecycle management, controller attachment, detach/shutdown transitions, service notifications, managed-task draining, and wrapper-result routing.

## Important APIs and Data Structures
Important APIs are `Session::attach`, `detach`, `shutdown`, `addOnDetach`, `addOnShutdown`, `appendService`, `handleDisconnect`, `wrapperReturn`, and internal `NotificationService` plus detach/shutdown helper methods.

## Control Flow
A session starts unattached, stores controller access on attach, calls controller connect/disconnect, and moves through Attached, Detached, and Shutdown states under a mutex. Detach notifies services in reverse order. Shutdown first waits for managed-code task-group completion, then notifies services and shuts down the dispatcher. Wrapper returns unwrap the session ref and forward result bytes.

## Dependencies
Depends on `Session.h`, service/task-dispatch abstractions, `TaskGroup`, bootstrap info, and wrapper-function buffers.

## Integration Points
It is the central coordinator for executor services, controller communication, bootstrap attach, notification callbacks, and SPS wrapper result delivery.

## Risks
Risks include state-machine races, callbacks running after state transitions, deadlocks from invoking services under locks, missed task-group close, and shutdown/destructor waits that never complete.

## Test and Build Signals
Signals include BootstrapInfo/session-adjacent tests, service tests, dispatcher shutdown tests, and wrapper-function/SPSCI tests that rely on `wrapperReturn` routing.
