# Research: sources/yasm/modules/preprocs/yapp/tests/rinclude.asm

## Purpose
Tests guarded recursive include behavior under YAPP preprocessing.

## Important APIs/Data Structures
Uses `%ifndef recurse`, `%define recurse`, `%include` of itself, an instruction, and `%endif`.

## Control Flow
The first pass through the file defines `recurse`, so a recursive include should be blocked by the guard from emitting indefinitely.

## Dependencies
Depends on `%ifndef` conditional state, `%define` tracking, include-token handling, and test harness path rewriting.

## Integration Points
Run by `yapp_test.sh` and compared to `rinclude.pre`.

## Risks
Since YAPP include callbacks are TODO, this fixture is tied to current preprocessing/extraction semantics and may not represent full include expansion.

## Test/Build Signals
Expected `.pre` output validates no infinite recursion and correct guarded output.
