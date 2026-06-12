# Research: sources/llvm-project/orc-rt/lib/executor/TaskDispatcher.cpp

## Purpose
Provides the out-of-line virtual destructor for the abstract `TaskDispatcher` base class.

## Important APIs and Data Structures
The important API is `TaskDispatcher::~TaskDispatcher() = default`.

## Control Flow
There is no dispatch behavior here; the file exists to supply a stable vtable/destructor definition for derived dispatchers.

## Dependencies
Depends on `TaskDispatcher.h`.

## Integration Points
Integrated by `Session`, `QueueingTaskDispatcher`, `ThreadPoolTaskDispatcher`, and test dispatchers that delete through base pointers.

## Risks
Risks are linkage-related: removing the definition can cause undefined references or incorrect polymorphic destruction.

## Test and Build Signals
Signals are successful executor linking and dispatcher/session unit tests that create and destroy derived dispatchers.
