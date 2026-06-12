# Research: sources/rust/src/tools/clippy/clippy_lints/src/ref_option_ref.rs

## Purpose
Implements `REF_OPTION_REF`, suggesting `Option<&T>` instead of `&Option<&T>` when the outer reference is immutable.

## Important APIs/Data Structures
The pass inspects HIR `TyKind::Ref` and `TyKind::Path` nodes. It extracts generic arguments from the `Option` path and checks whether the inner type argument is also an immutable reference.

## Control Flow
`check_ty` matches immutable `&Option<...>` types, confirms the path resolves to diagnostic `Option`, rejects parenthesized generics, finds the type argument, and emits a suggestion replacing the whole type with `Option<inner_ref>`.

## Dependencies
Uses rustc HIR type syntax, Clippy path-segment and snippet helpers, diagnostic item lookup, and suggestion APIs.

## Integration Points
Runs as a late type lint. Because it changes public API surface, it is pedantic rather than a machine-applied style lint.

## Risks
Applying the suggestion to public APIs can be breaking. Mutable references and unusual generic syntax are intentionally excluded.

## Test/Build Signals
Tests should cover immutable and mutable outer refs, immutable and mutable inner refs, path aliases/imports resolving to `Option`, parenthesized generic syntax, public API examples, and macro spans.
