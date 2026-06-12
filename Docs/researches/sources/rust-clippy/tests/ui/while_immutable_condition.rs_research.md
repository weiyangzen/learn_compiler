# Research: sources/rust-clippy/tests/ui/while_immutable_condition.rs

## Purpose
Tests detection of `while` loops whose condition cannot change during the loop body, which may indicate infinite or never-running loops.

## Important APIs/Data Structures
Primary lint: `clippy::while_immutable_condition`. Uses helper functions taking values, shared refs, mutable refs, constants, `Cell`, closures, tuple fields, methods on `Counter`, `break`, `return`, and block conditions.

## Control Flow
Functions group immutable conditions, mutable but unused condition variables, shared-reference-only use, constants, interior mutability, self mutation, and break/return cases.

## Dependencies
Depends on standard `Cell`, borrow/mutation analysis, and Clippy UI comments.

## Integration Points
Exercises local mutation tracking, shadowing, field mutation, method calls, closures, and condition blocks.

## Risks
The lint must avoid false positives for interior mutability, function calls, mutable borrows, and conditions with side effects.

## Test/Build Signals
`warn` plus `//~` comments define expected diagnostics.
