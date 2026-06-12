# Research: sources/rust/tests/ui/loops/loop-break-never-type-mismatch.rs

## Purpose
Checks loop typing, reachability, control-flow, and diagnostic behavior for a compact loop-oriented regression case. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `loop break never type mismatch`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `loop_break_return`, `loop_break_loop`, `loop_break_break`, `loop_break_return_2`, `get_void`, `loop_break_void`, `get_never`, `loop_break_never`, `main`; enums `Void`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `break` control flow, `return` paths, `panic!` calls.

## Dependencies
feature gates or feature-like attributes `never_type`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=2.

## Source-Derived Notes
- Notable comments: ! Tests type mismatches with `break` and diverging types in loops.
- Macro calls present: `panic`.
