# Research: sources/rust-clippy/tests/ui/while_float.rs

## Purpose
Ensures loops controlled by floating-point comparisons are flagged because floating increments can make termination fragile.

## Important APIs/Data Structures
Primary lint: `clippy::while_float`. Uses simple `while` loops over `f32`, inferred float, and integer counters.

## Control Flow
Two float-controlled loops trigger diagnostics; an integer loop is the non-linting control.

## Dependencies
Only primitive numeric types and Clippy UI harness are involved.

## Integration Points
Validates expression type classification for while conditions.

## Risks
The lint should avoid integer comparisons and focus on float comparison conditions.

## Test/Build Signals
`deny(clippy::while_float)` turns marked float loops into required diagnostics.
