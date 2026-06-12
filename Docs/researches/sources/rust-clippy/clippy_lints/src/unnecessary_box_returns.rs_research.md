# Research: sources/rust-clippy/clippy_lints/src/unnecessary_box_returns.rs

## Purpose
Defines `UNNECESSARY_BOX_RETURNS`, warning when functions return `Box<T>` for small sized `T`.

## Important APIs/Data Structures
`UnnecessaryBoxReturns` stores API-breaking policy and maximum size; `check_fn_item` performs shared analysis for items, inherent methods, and trait items.

## Control Flow
The pass skips exported APIs when configured, skips functions whose name contains `box`, resolves the return type from the function signature, extracts `boxed_ty`, checks sizedness and approximate size, then suggests returning `T` directly with a note about changing return expressions.

## Dependencies
Uses Clippy config, rustc effective visibility, fn signatures, `boxed_ty`, `approx_ty_size`, and diagnostics.

## Integration Points
Late pass hooks cover free functions, trait items, and inherent impl methods while ignoring trait impl methods.

## Risks
Returning a box may be intentional for ABI, allocation ownership, or move-cost reasons. The size threshold and exported API guard reduce but do not eliminate false positives.

## Test/Build Signals
Test free functions, inherent methods, trait declarations, trait impl suppression, exported API gating, function names containing `box`, unsized `Box<dyn Trait>`, and threshold boundaries.
