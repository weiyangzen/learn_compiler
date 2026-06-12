# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_zero_suggestions.rs

## Purpose
Suggests preserving `NonZero` types when converting `x.get()` to a primitive integer, especially in division and remainder operations.

## Important APIs/data structures
`NON_ZERO_SUGGESTIONS` is a late lint. `get_target_non_zero_type` maps primitive integer target types to the corresponding `NonZero*` type name. `get_arg_snippet` removes the `.get` suffix from the argument snippet.

## Control flow
`check_expr` gives machine-applicable checking to RHS operands of `/` and `%`, and maybe-incorrect checking to standalone conversion expressions not nested in a binary operation. `check_non_zero_conversion` recognizes single-argument function calls around `receiver.get()`, confirms the receiver ADT is diagnostic `NonZero`, derives the target non-zero type from the call result type, and emits a replacement.

## Dependencies
Uses HIR calls and method calls, typeck result and receiver types, diagnostic name lookup for `NonZero`, rustc integer type kinds, and snippet utilities.

## Integration points
Runs as a late expression lint and relies on type checking to know both the primitive conversion result and source `NonZero` wrapper.

## Risks
The suggestion names are unqualified (`NonZeroU64`), so imports or paths may be required. Non-binary contexts are only maybe-correct because preserving `NonZero` may not match surrounding API expectations.

## Test/build signals
Tests should cover signed/unsigned targets, division and remainder RHS, standalone conversions, parent binary suppression, imported and unimported `NonZero` names, and non-NonZero receivers.
