# Research: sources/yasm/modules/preprocs/nasm/tests/nasmpp-nested.asm

## Purpose
Exercises nested `%rep` blocks and macro-local `%assign` values, including a known failing or diagnostic path.

## Important APIs/Data Structures
Defines `WORK_1`, `WORK_2`, and `DONT_WORK_1` macros with `%%count` locals, `%error`, and nested `%rep`/`%endrep`.

## Control Flow
Each macro sets local counters, emits diagnostic `%error` messages, and enters one or more repeat loops. The final macro nests repeats driven by two macro-local assigned variables.

## Dependencies
Depends on macro-local symbol generation, repeat nesting counters, `defining->rep_nest`, and `%error` macro expansion.

## Integration Points
Run by `nasmpp_test.sh`; expected diagnostics and binary output are stored beside the fixture.

## Risks
Nested `%rep` state is complex and easy to corrupt during macro expansion. Diagnostics are part of expected behavior and may change with macro-local expansion timing.

## Test/Build Signals
Passing means output and `.errwarn` match expected files, proving no crash in nested repeat handling.
