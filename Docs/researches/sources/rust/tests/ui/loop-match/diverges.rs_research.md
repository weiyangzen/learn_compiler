# Research: sources/rust/tests/ui/loop-match/diverges.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. The source is expected to build successfully. The filename topic is `diverges`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `break_to_block_unit`, `break_to_block_value`, `infinite_a`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `break_to_block_unit`, `break_to_block_value`, `infinite_a`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `match` expressions, `break` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`; test directives `compile-flags: -Zvalidate-mir`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised.

## Test/Build Signals
directives: build-pass; compile-flags: -Zvalidate-mir. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Test that a #[loop_match] without an explicit break from the loop generates valid MIR..
- Lint/topic tokens seen in source: `incomplete_features`.
