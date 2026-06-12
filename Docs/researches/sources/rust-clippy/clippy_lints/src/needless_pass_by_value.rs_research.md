# Research: sources/rust-clippy/clippy_lints/src/needless_pass_by_value.rs

## Purpose
Warns when a function takes a non-`Copy` argument by value even though the body never consumes or moves it, recommending a reference or more specific borrowed type.

## Important APIs/Data Structures
`NeedlessPassByValue` is a late lint pass. `MovedVariablesCtxt` implements `expr_use_visitor::Delegate` and records locals consumed by value. Helpers include `requires_exact_signature`, `get_spans`, and `extract_clone_suggestions`.

## Control Flow
`check_fn` skips expansions, non-Rust ABI/proc-macro-signature functions, closures, trait methods, and trait impls. It elaborates caller bounds, records moved parameters, then examines each parameter for by-value non-`Copy`, sized, non-function/range-bound, non-`Borrow`-constrained candidates. For `Vec<T>` and `String`, it suggests slice/`str` types and updates simple clone/as_str calls; otherwise it suggests adding `&`.

## Dependencies
Uses Clippy type utilities, trait selection, HIR fn metadata, lang/diagnostic items, expr-use visitor, source snippets, and Rust trait obligation checks for possible `Copy`.

## Integration Points
Shares exact-signature filtering with `needless_pass_by_ref_mut` and relies on trait environment behavior from rustc type checking.

## Risks
Generic bounds and borrowing style are judgment calls. The lint may miss closure-contained uses and deliberately avoids APIs where signature changes are constrained.

## Test/Build Signals
UI tests should cover moved vs borrowed params, `Vec`/`String` special cases, trait bounds, `Borrow`, fn traits, range bounds, proc macros, and trait impl exclusions.
