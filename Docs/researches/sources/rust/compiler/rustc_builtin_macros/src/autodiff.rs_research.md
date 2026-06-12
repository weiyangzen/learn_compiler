# Research: sources/rust/compiler/rustc_builtin_macros/src/autodiff.rs

## Purpose
Implements the `#[autodiff]`-style builtin attribute expansion for LLVM Enzyme integration. It annotates the original function with `#[rustc_autodiff]`, generates a differentiated wrapper function, and creates a body that calls `std::intrinsics::autodiff`.

## Important APIs/Data Structures
- Public re-exports `expand_forward` and `expand_reverse` dispatch to `expand_with_mode` with `DiffMode::Forward` or `DiffMode::Reverse`.
- `from_ast` converts attribute meta items into a `RustcAutodiff` config containing mode, width, return activity, and input activities.
- `gen_enzyme_decl` derives the differentiated function signature from the primal signature and activity annotations.
- `call_autodiff` builds the intrinsic call statement.
- `gen_turbofish_expr`, `assure_mut_ref`, and token helpers support generic function references and shadow arguments.

## Control flow
Expansion first verifies that the annotated target is a free function, statement item, or associated function. It parses the attribute list, injects the mode and width into a token stream for `#[rustc_autodiff(...)]`, validates the activity configuration, and computes the differentiated signature. It then builds a wrapper body that casts the primal function to a function pointer, passes the differentiated function path, and packages wrapper inputs into a tuple. Finally it returns two annotatables: the original with `#[rustc_autodiff]`, and the generated derivative function with configured autodiff metadata.

## Dependencies
Depends on `rustc_ast::expand::autodiff_attrs::{DiffActivity, DiffMode, validators}`, `rustc_hir::attrs::RustcAutodiff`, rustc AST/token APIs, `ExtCtxt`, `thin_vec`, `tracing`, and local autodiff diagnostics in `errors`.

## Integration points
Connects frontend attribute syntax to HIR autodiff metadata and ultimately the `intrinsics::autodiff` lowering path. It must work for free functions and associated functions, preserve visibility/generics, and cooperate with `#[inline(never)]` propagation.

## Risks
The expansion assumes argument patterns are identifiers and panics/todos otherwise. Activity count, return handling, and width handling are easy to desynchronize from Enzyme expectations. Reverse-mode shadow arguments mutate pointer/reference types, so invalid activity/type validation is critical. Associated-function paths use `Self::method::<...>`, making generic and impl-context hygiene sensitive.

## Test/build signals
Important signals include UI/compile tests for invalid activity names, invalid width, wrong activity counts, free versus associated functions, generic functions, reverse-mode shadow arguments, and generated `#[rustc_autodiff]` metadata. Build signals also include changes in `RustcAutodiff`, `DiffActivity`, or `std::intrinsics::autodiff` signatures.
