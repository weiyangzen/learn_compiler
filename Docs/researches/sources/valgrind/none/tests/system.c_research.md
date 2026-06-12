# Research: sources/valgrind/none/tests/system.c

## Purpose
Checks that Valgrind tolerates libc `system()` implementations that use clone-like process creation.

## Important APIs/Data Structures
`system` is the central API, invoked with `../../tests/true`.

## Control Flow
`main` calls `system` once and returns 0 without inspecting the status.

## Dependencies
Depends on a built `../../tests/true` helper and libc shell/process creation behavior.

## Integration Points
Integrates with Valgrind process creation wrappers for `system` and child execution.

## Risks
Because the return value is ignored, the test detects Valgrind crashes or unsupported clone paths rather than command failure.

## Test/Build Signals
Pass signal is clean exit after launching the helper.
