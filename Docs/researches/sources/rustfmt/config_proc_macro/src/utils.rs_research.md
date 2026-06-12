# Research: sources/rustfmt/config_proc_macro/src/utils.rs

## Purpose
Holds small token-generation utilities shared by proc macro implementation files.

## Important APIs/data structures
Exports `fold_quote`, `is_unit`, and feature-gated `debug_with_rustfmt`. `fold_quote` accumulates quoted token fragments from an iterator.

## Control flow
`fold_quote` folds over input items, appending each generated token fragment. `is_unit` matches `syn::Fields::Unit`. `debug_with_rustfmt` pipes generated tokens to a rustfmt process and prints formatted output to stderr.

## Dependencies
Depends on `proc_macro2`, `quote`, and `syn`; debug mode additionally uses `std::process::Command`, `RUSTFMT`, and stdio.

## Integration points
Used heavily by `item_enum.rs` for generated match arms and variant lists. Debug printing is invoked from `lib.rs` when the feature is enabled.

## Risks
`fold_quote` repeatedly re-quotes the accumulator, which is simple but can be inefficient for very large inputs. Debug mode panics on rustfmt spawn/write/output failures.

## Test/build signals
Indirect compile coverage comes from macro smoke tests and any downstream config macro expansions.
