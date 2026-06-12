# Research: sources/rust-clippy/clippy_lints_internal/src/produce_ice.rs

## Purpose

This is a test-only internal lint used to trigger Clippy's customized internal compiler error path. It does not intend to emit its own lint message; it schedules a delayed bug when a specially named function is seen.

## Important APIs/Data Structures

The file declares `PRODUCE_ICE` and `ProduceIce` as an early lint pass. `is_trigger_fn` recognizes a normal function named `it_looks_like_you_are_trying_to_kill_clippy` and ignores closures.

## Control Flow

`check_fn` receives every AST-level function. If `is_trigger_fn` returns true, it calls `cx.sess().dcx().span_delayed_bug` with the function span and a fixed message. No diagnostic lint emission path is used.

## Dependencies

It depends on rustc AST node IDs and function kinds, `EarlyContext`, `EarlyLintPass`, `LintContext`, lint declaration macros, and spans.

## Integration Points

`lib.rs` registers `ProduceIce` as an early pass. Test suites can define the trigger function to exercise Clippy's ICE rendering and error handling without depending on an accidental compiler failure.

## Risks

Because it intentionally creates a delayed bug, it must stay restricted to internal testing. The trigger is only a name check, so any test or source accidentally defining that function while the lint is enabled will fail hard.

## Test/Build Signals

The relevant test signal is an expected ICE-style failure in Clippy's internal tests. A normal build validates the early pass and lint declaration, but successful runtime use means the compiler reports the delayed bug.
