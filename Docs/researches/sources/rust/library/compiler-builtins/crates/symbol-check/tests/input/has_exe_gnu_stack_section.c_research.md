# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/has_exe_gnu_stack_section.c

## Purpose

This C fixture forces an object that requests an executable stack, used to verify `.note.GNU-stack` executable-bit diagnostics.

## Important APIs/Data Structures

It declares `intermediate` and defines `hack` with a GNU C nested function `store`, which is a known way to require an executable stack on GCC.

## Control Flow

The test compiles this C file to an object. On supported GNU-like non-Windows compilers, symbol-check should see `.note.GNU-stack` marked executable and fail.

## Dependencies

Dependencies are GNU C nested function support and target object metadata.

## Integration Points

It integrates with `exe_stack::test_exe_gnu_stack_section`.

## Risks

Clang and MSVC do not support the required nested-function behavior, so the test skips them. ppc64be and no-OS targets have special stack metadata expectations.

## Test/Build Signals

Expected signal is symbol-check failure stating `.note.GNU-stack section marked SHF_EXECINSTR` on supported targets.
