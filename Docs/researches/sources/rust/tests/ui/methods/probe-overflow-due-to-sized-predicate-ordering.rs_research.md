# Research: sources/rust/tests/ui/methods/probe-overflow-due-to-sized-predicate-ordering.rs

## Purpose
- This test stresses method probing so candidate search reports the intended error without infinite recursion or unnecessary work.
- Source comments emphasize: Regression test due to #123279 Ensure that `T: Sized + Job` by reordering the explicit `Sized` to where the implicit sized pred would go.

## Important APIs/Data Structures
- Functions: `run_once`, `main`.
- Structs: `LoopingJobService`.
- Traits: `Job`, `AsJob`.
- Impl blocks under test: `impl Job for F`, `impl AsJob for T`, `impl Job for LoopingJobService`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
