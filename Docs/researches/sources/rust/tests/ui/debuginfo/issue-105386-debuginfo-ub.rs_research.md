# Research: sources/rust/tests/ui/debuginfo/issue-105386-debuginfo-ub.rs

## Purpose
This run-pass test guards against debuginfo-triggered UB or miscompilation under high optimization and MIR optimization. It covers issue 105386 with closure captures of a zero-sized receiver.

## Important APIs/Data Structures
`TranslatorI` is a unit struct with methods `visit_pre(self)` and `flags(&self)`. `visit_pre` chains `Option::map` and `unwrap_or_else` closures that call `self.flags()`.

## Control Flow
`main()` constructs the unit value `TranslatorI` and calls `visit_pre`. `Some(())` makes the `map` closure run and `unwrap_or_else` remain cold.

## Dependencies
It uses edition 2021, `Option`, closures, `-Copt-level=3`, `-Cdebuginfo=2`, and `-Zmir-opt-level=3`.

## Integration Points
The test combines closure capture lowering, by-value `self`, optimized MIR, and debuginfo location metadata.

## Risks
The compact body is sensitive to optimization shape. Replacing `Some(())` or removing either closure may stop exercising the original bug.

## Test/Build Signals
Expected signal is successful optimized compilation and execution.
