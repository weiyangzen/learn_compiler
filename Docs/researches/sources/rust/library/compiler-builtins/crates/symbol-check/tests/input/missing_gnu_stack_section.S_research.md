# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/missing_gnu_stack_section.S

## Purpose

This assembly fixture creates an object with executable code but no `.note.GNU-stack` section, a negative case for ELF stack-safety checking.

## Important APIs/Data Structures

It declares global `func`, emits a `nop`, and includes wasm-specific `.functype`, `.type`, and `end_function` directives when `__wasm__` is defined.

## Control Flow

The test compiles the assembly to an object. For ordinary ELF OS targets, symbol-check treats executable sections without `.note.GNU-stack` as requiring an executable stack.

## Dependencies

Dependencies are the assembler invoked by `cc` and target-specific assembly syntax support.

## Integration Points

It integrates with `exe_stack::test_missing_gnu_stack_section`.

## Risks

Non-ELF, no-OS, MSVC, wasm, and ppc64be behavior differs, so tests skip or expect success in those cases.

## Test/Build Signals

Expected signal is symbol-check failure mentioning no `.note.GNU-stack section` on supported ELF OS targets.
