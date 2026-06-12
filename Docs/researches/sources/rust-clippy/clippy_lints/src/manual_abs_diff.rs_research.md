# Research: sources/rust-clippy/clippy_lints/src/manual_abs_diff.rs

## Purpose
Implements `MANUAL_ABS_DIFF`, detecting `if a > b { a - b } else { b - a }`-style absolute difference and suggesting `a.abs_diff(b)`.

## Important APIs/Data Structures
`ManualAbsDiff` stores MSRV. The main helpers are `are_ty_eligible`, which restricts linting to integer or `Duration` types with appropriate MSRV, and `is_sub_expr`, which validates subtraction branches.

## Control Flow
`check_expr` matches non-expanded if/else expressions with comparison conditions. It normalizes `<`/`>` direction into candidate `a` and `b`, verifies eligible types, and checks both branches are corresponding subtractions. For signed integers, `is_sub_expr` requires a cast to the unsigned counterpart. The suggestion may reorder unsuffixed numeric literals and downgrades applicability when comments are inside branches.

## Dependencies
Uses `higher::If`, type peeling/counting references, `eq_expr_value`, `Sugg`, MSRV constants for `abs_diff`, and comment detection.

## Integration Points
Runs as a standalone late lint pass. The pass coordinates with Clippy config MSRV and Rust type checking to avoid suggesting unavailable methods.

## Risks
Side effects inside operands are guarded mostly by value equality and simple pattern matching; complex semantically equivalent forms are not recognized. Signed integer support is conservative and requires explicit cast shape.

## Test/Build Signals
Tests should cover integer and `Duration` MSRV gates, signed casts, reversed comparisons, comments affecting applicability, references, and unsuffixed literals. No tests are embedded here.
