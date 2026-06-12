# Research: sources/rust-clippy/clippy_lints/src/operators/erasing_op.rs

## Purpose
Detects operations that always erase a value to zero, such as multiplication by zero, bit-and with zero, or zero divided by another value.

## Important APIs/Data Structures
`check` dispatches by operator. `check_op` tests a candidate zero operand. `different_types` prevents linting when input and output types differ.

## Control Flow
For `*` and `&`, both sides are tested for local constant zero. For `/`, only the left operand is tested. Matching operations emit `ERASING_OP`.

## Dependencies
Uses `ConstEvalCtxt::with_env`, `Constant::Int`, `same_type_modulo_regions`, `TypeckResults`, and `span_lint`.

## Integration Points
Invoked for non-expanded binary expressions from the operator pass.

## Risks
Type differences may indicate overloaded or conversion behavior, so the lint avoids those. It only catches locally evaluable zero constants.

## Test/Build Signals
Tests should include multiplication, division, bit-and, references, type mismatch avoidance, const values, and overloaded operator scenarios.
