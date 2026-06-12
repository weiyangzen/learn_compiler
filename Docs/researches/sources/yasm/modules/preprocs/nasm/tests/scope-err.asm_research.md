# Research: sources/yasm/modules/preprocs/nasm/tests/scope-err.asm

## Purpose
Exercises `%scope`/`%endscope` single-line macro shadowing and error handling for an extra `%endscope`.

## Important APIs/Data Structures
Uses `%define a ...`, `%error a`, nested `%scope`, and three `%endscope` directives.

## Control Flow
Macro `a` is redefined in nested scopes, `%error` emits the active expansion at each level, and the final unmatched `%endscope` should produce an error.

## Dependencies
Depends on context/local macro scope management in `nasm-pp.c` and `%error` expansion behavior.

## Integration Points
Run by `nasmpp_test.sh` with expected output in `scope-err.errwarn`.

## Risks
Scope stack bugs can leak inner definitions outward or miss underflow diagnostics. Expected output includes deliberate diagnostics.

## Test/Build Signals
Passing requires exact expected warning/error sequence without crashing.
