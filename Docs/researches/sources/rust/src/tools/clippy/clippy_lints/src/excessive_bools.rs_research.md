# Research: sources/rust/src/tools/clippy/clippy_lints/src/excessive_bools.rs

## Purpose
Implements `FN_PARAMS_EXCESSIVE_BOOLS` and `STRUCT_EXCESSIVE_BOOLS`, pedantic lints that flag APIs or structs with more boolean parameters/fields than configured.

## Important APIs/Data Structures
`ExcessiveBools` stores `max_struct_bools` and `max_fn_params_bools` from `Conf`. `has_n_bools` counts boolean types with an overflow-subtraction idiom.

## Control Flow
Struct items are linted when their field count exceeds the threshold, enough fields are bools, no `repr` attribute exists, and the item is not from expansion. Required trait methods and normal functions are linted for Rust ABI declarations above threshold. Trait impl methods are skipped to avoid forcing signature changes.

## Dependencies
Uses `clippy_utils::{is_bool, has_repr_attr, get_parent_as_impl}`, diagnostics, HIR item/function hooks, and rustc ABI metadata.

## Integration Points
Runs as a late lint over items, trait items, and function bodies. It is configuration-driven.

## Risks
The lint is style/API guidance and can be noisy for FFI-like or bitfield structures; `repr` and non-Rust ABI checks suppress some of those cases.

## Test/Build Signals
Tests should cover thresholds, exactly-at-threshold cases, structs with `repr`, trait required methods, trait impl methods, extern functions, macro expansions, and mixed bool/non-bool parameters.
