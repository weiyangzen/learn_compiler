# Research: sources/rust/tests/ui/consts/auxiliary/const_mut_refs_crate.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const mut refs crate`. It is scoped to `sources/rust/tests/ui/consts/auxiliary` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is governed by compiletest defaults and any adjacent stderr baselines.

## Important APIs/Data Structures
- `static mut` is declared in `pub static mut FOO: &'static mut i32 = &mut 42;`.
- `static mut` is declared in `pub static mut BAR: &'static mut i32 = unsafe { FOO };`.
- `static INNER_MOD_FOO` is declared in `pub static INNER_MOD_FOO: &'static i32 = &43;`.
- `static INNER_MOD_BAR` is declared in `pub static INNER_MOD_BAR: &'static i32 = INNER_MOD_FOO;`.

## Control Flow
- defines 4 static item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- This file is an auxiliary crate consumed by a sibling UI test rather than a standalone user-facing test.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- No explicit compiletest header directives were found in the source; default UI-test handling applies.
