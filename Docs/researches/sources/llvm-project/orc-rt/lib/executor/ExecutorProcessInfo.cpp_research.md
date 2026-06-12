# Research: sources/llvm-project/orc-rt/lib/executor/ExecutorProcessInfo.cpp

## Purpose
Implements host executor process detection for page size and target triple.

## Important APIs and Data Structures
APIs are `ExecutorProcessInfo::Detect` and `ExecutorProcessInfo::detectPageSize`, producing page-size and target-triple metadata.

## Control Flow
Detection queries the OS page size, validates it, and combines it with compile-time target-triple information to produce an `ExecutorProcessInfo` result.

## Dependencies
Depends on `ExecutorProcessInfo.h`, `Math.h`, assertions, C string helpers, and `unistd.h` for `sysconf`.

## Integration Points
Used by bootstrap creation and session process-info accessors; memory-map code relies on the detected page size for reservation alignment.

## Risks
Risks include platform-specific `sysconf` failures, incorrect compile-target macros, and accepting non-power-of-two or too-small page sizes.

## Test and Build Signals
Signals are ExecutorProcessInfo tests for detection success, power-of-two page size, sysconf match, nonempty/structured triples, architecture/OS matching, and explicit construction.
