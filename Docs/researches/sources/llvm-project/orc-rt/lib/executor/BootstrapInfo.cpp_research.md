# Research: sources/llvm-project/orc-rt/lib/executor/BootstrapInfo.cpp

## Purpose
Implements construction and accessors for the bootstrap information sent to an executor session.

## Important APIs and Data Structures
`BootstrapInfo::CreateDefault`, `BootstrapInfo::processInfo`, symbol/value maps, and builder callbacks for default symbols and values.

## Control Flow
`CreateDefault` detects process info, populates default symbols and values through caller-provided builders, and returns either a populated `BootstrapInfo` or the first error. `processInfo` exposes the stored executor process metadata.

## Dependencies
Depends on `BootstrapInfo.h`, `ExecutorProcessInfo.h`, and `Session.h` for default session symbols.

## Integration Points
Used when a controller attaches to a `Session` and by tests that validate default bootstrap symbol/value tables.

## Risks
Risks include missing required bootstrap symbols, builder errors being swallowed, and stale process info if detection assumptions change.

## Test and Build Signals
Signals are BootstrapInfo unit tests for explicit construction, defaults, session symbols, SPSCI symbols, builder customization, error propagation, and mutability.
