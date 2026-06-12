# Research: sources/rust/library/compiler-builtins/builtins-test/tests/shift.rs

## Purpose
This file tests arithmetic and logical shift intrinsics for 32-, 64-, and 128-bit integer widths.

## Important APIs/Data Structures
The `shift!` macro generates tests for `__ashlsi3`, `__ashldi3`, `__ashlti3`, `__ashrsi3`, `__ashrdi3`, `__ashrti3`, `__lshrsi3`, `__lshrdi3`, and `__lshrti3`.

## Control Flow
Each generated test imports one builtin and calls `fuzz_shift`, which feeds a small deterministic set of values and shift amounts from the shared fuzz-length table. Expected results use Rust `wrapping_shl` or `wrapping_shr` methods.

## Dependencies
It depends on `builtins_test::*` and `compiler_builtins::int::shift`.

## Integration Points
These symbols are core compiler runtime helpers for shifts not directly supported by target instructions or for oversized integer widths.

## Risks
Shift semantics must match Rust wrapping behavior for the tested shift counts. Because `fuzz_shift` is intentionally small, it assumes shift routines are simple; unusual target-specific lowering bugs may need broader tests elsewhere.

## Test/Build Signals
Included in the standard `builtins-test` suite. Failures report function name, input, shift count, expected value, and builtin value.
