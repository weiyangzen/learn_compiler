# Research: sources/rust/src/tools/clippy/clippy_lints/src/single_range_in_vec_init.rs

## Purpose

Implements the suspicious `SINGLE_RANGE_IN_VEC_INIT` lint, detecting `[0..n]` and `vec![0..n]` forms that create a one-element collection containing a range.

## Important APIs/Data Structures

`SuggestedType` distinguishes array and `Vec` syntax for messages and span validation. The pass uses `VecArgs::hir`, `root_macro_call_first_node`, range desugaring checks, trait implementation queries, snippets, and integer literal suffix inspection.

## Control Flow

`check_expr` first recognizes a one-element array literal or `vec!` macro. It then requires the inner expression to be a range struct desugaring and validates the source text delimiters. If the range start type implements `Step`, it can suggest collecting the range into a `Vec`. If the end expression is a usable usize-like integer and the element type is `Copy`, it can suggest `[start; len]` or `vec![start; len]` style replacement for the inner range.

## Dependencies

Depends on HIR expression forms, macro utilities, diagnostic item `range_step`, lang item `Copy`, no-std detection, source snippet utilities, and rustc range desugaring markers.

## Integration Points

The lint integrates with both array syntax and the standard `vec!` macro. It avoids suggesting `std::vec::Vec` collection in no-std crates, and its fixes depend on trait availability.

## Risks

Source-text checks are important because macro expansions and unusual formatting can make span replacement unsafe. Suggestions can be semantically wrong if the user intentionally wanted a range element, so diagnostics are conditional and applicability is maybe incorrect.

## Test/Build Signals

Tests should include arrays, `vec!`, macro-generated code, no-std mode, types with and without `Step`, `Copy` and non-`Copy` starts, unsuffixed and non-usize ends, inclusive ranges if unsupported, and rustfix output.
