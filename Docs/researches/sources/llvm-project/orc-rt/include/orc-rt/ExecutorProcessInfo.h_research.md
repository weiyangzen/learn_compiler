# Research: sources/llvm-project/orc-rt/include/orc-rt/ExecutorProcessInfo.h

## Purpose
Declares host process information APIs for the ORC executor runtime.

## Important APIs/Data Structures
`ExecutorProcessInfo` stores a target triple string and page size. Public APIs include explicit construction, `Detect`, `targetTriple`, `pageSize`, `detectTargetTriple`, and `detectPageSize`.

## Control Flow
The header only declares detection and accessors; implementation decides platform-specific detection and failure behavior through `Expected`.

## Dependencies
Depends on `orc-rt/Error.h` and `<string>`.

## Integration Points
Stored by `Session`, exposed through `BootstrapInfo::processInfo`, and used by memory services to know page size and target identity.

## Risks
Detection can fail for page size, so callers must check `Expected`. Target triple detection returns a string directly and may encode platform assumptions in the implementation.

## Test/Build Signals
Runtime tests should validate detected page size is nonzero and target triple is stable for the host.
