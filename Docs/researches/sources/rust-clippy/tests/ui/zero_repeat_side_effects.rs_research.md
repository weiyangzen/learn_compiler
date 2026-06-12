# Research: sources/rust-clippy/tests/ui/zero_repeat_side_effects.rs

## Purpose
Tests warning when array or `vec!` repeat syntax with length zero still contains an expression with side effects that will not run.

## Important APIs/Data Structures
Primary lint: `clippy::zero_repeat_side_effects`. Uses function `f`, `println!`, repeat arrays, `vec!`, macros, constants, nested expressions, `drop`, `Some`, `S::new`, and match assignment contexts.

## Control Flow
Literal zero repeats with calls trigger diagnostics; const zero, positive repeats, and non-call constructors mostly act as controls. Issue functions cover macro lengths and nested side effects.

## Dependencies
Depends on repeat expression analysis, side-effect classification, and macro expansion behavior.

## Integration Points
Validates lint across let initializers, assignments, standalone expressions, function arguments, nested constructors, and match arms.

## Risks
The lint must avoid flagging harmless constant construction while catching calls hidden in nested expressions.

## Test/Build Signals
UI comments mark expected diagnostics; related unfixable files cover suggestion applicability.
