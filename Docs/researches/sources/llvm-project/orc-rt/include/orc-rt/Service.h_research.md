# Research: sources/llvm-project/orc-rt/include/orc-rt/Service.h

## Purpose
Defines the base interface for resources managed by an ORC-RT `Session`.

## Important APIs/Data Structures
`Service` declares `OnCompleteFn`, virtual destructor, pure virtual `onDetach`, and pure virtual `onShutdown`.

## Control Flow
Implementations receive exactly one detach notification before shutdown and an eventual shutdown notification. Both lifecycle methods are asynchronous through completion callbacks.

## Dependencies
Depends on `Error.h` and `move_only_function.h`.

## Integration Points
Implemented by services such as `NativeDylibManager` and `SimpleNativeMemoryMap`; owned and sequenced by `Session`.

## Risks
Service implementers must call completion callbacks exactly once. JIT'd code may concurrently call services during detach, so implementations need their own synchronization.

## Test/Build Signals
Session lifecycle tests should verify service callback ordering and exactly-once behavior.
