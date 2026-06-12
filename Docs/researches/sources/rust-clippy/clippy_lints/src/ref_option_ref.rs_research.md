# Research: sources/rust-clippy/clippy_lints/src/ref_option_ref.rs

## Purpose
This file implements `REF_OPTION_REF`, which suggests using `Option<&T>` instead of `&Option<&T>` because references are `Copy` and the outer shared reference is usually unnecessary.

## Important APIs/Data Structures
The pass inspects HIR type nodes. It looks for an outer immutable `TyKind::Ref`, an inner `Option` path with non-parenthesized generic args, and a generic type argument that is itself an immutable reference.

## Control Flow
`check_ty` pattern-matches the nested type shape. When it finds `&Option<&T>`, it emits a suggestion replacing the entire type with `Option<&T>` using the inner type snippet.

## Dependencies
The file uses `last_path_segment`, source snippets, diagnostic suggestions, rustc HIR generic/type structures, `Mutability`, and diagnostic symbol lookup for `Option`.

## Integration Points
It is a late type lint and can run wherever HIR type annotations appear. It is categorized as pedantic because changing public APIs can be breaking.

## Risks
Although the type simplification is often valid, applying it to public interfaces changes API signatures. The suggestion is marked `MaybeIncorrect` to reflect that broader compatibility risk.

## Test/Build Signals
Tests should cover immutable outer and inner refs, mutable refs that should not lint, aliased/imported `Option`, parenthesized generic args, public API examples, and macro spans. Build signals include HIR generic-argument representation changes.
