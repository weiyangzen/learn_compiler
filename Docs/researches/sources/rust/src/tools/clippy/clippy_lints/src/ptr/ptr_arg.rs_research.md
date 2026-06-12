# Research: sources/rust/src/tools/clippy/clippy_lints/src/ptr/ptr_arg.rs

## Purpose
Suggests accepting slice-like borrowed types (`&str`, `&[T]`, `&Path`) instead of references to owned containers (`&String`, `&Vec<T>`, `&PathBuf`) and handles `&Cow` specially.

## Important APIs/Data Structures
Primary entries are `check_body` and `check_trait_item`. `PtrArg` describes a lintable parameter, `RefPrefix` preserves lifetime/mutability, `DerefTy` represents the replacement target, and `PtrArgResult`/`PtrArgReplacement` track body-usage viability and method-call rewrites such as `.clone()` to `.to_owned()`.

## Control Flow
`check_fn_args` identifies reference parameters whose written type name directly matches `Vec`, `String`, `PathBuf`, or `Cow`, preserving lifetimes and element type spans. Trait items emit signature-only suggestions for immutable args. Body analysis walks uses of each parameter, follows simple local bindings, allows indexing and methods available on dereferenced forms, records known method renames, and skips arguments used in ways that require the owned container type. Accepted results emit multipart suggestions for both the parameter type and affected method calls.

## Dependencies
Uses rustc ABI filtering, HIR visitors, type inference and trait obligation checks for dynamic trait predicates, diagnostic item names, `VEC_METHODS_SHADOWING_SLICE_METHODS`, lint allowance checks, source text spans, and typeck adjustments.

## Integration Points
Called by the `Ptr` pass for function bodies and trait items. It relies on `Ptr` to avoid non-Rust ABI and trait-impl contexts in surrounding dispatch.

## Risks
Changing argument types can break callers, function pointers, and public APIs; the lint docs warn about this. Body-use analysis is conservative but complex, especially with local rebinding, dynamic trait constraints, mutable references, and method availability.

## Test/Build Signals
Tests should cover `&Vec`, `&String`, `&PathBuf`, `&Cow`, lifetimes/mutability, trait items, method rename suggestions, local rebinding, skip cases requiring owned methods, dynamic trait predicates, lint allowances, and ABI suppression.
