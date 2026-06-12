# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/bounds.rs

## Purpose
This file implements trait-bound inlay hints for implicit `Sized` bounds on generic type parameters.

## Important APIs/Data Structures
The entry point is `pub(super) fn hints(...) -> Option<()>`, which receives an `ast::GenericParamList`. It uses `InlayHintsConfig::sized_bound`, `ast::GenericParamList::type_or_const_params`, and `FamousDefs::core_marker_Sized`. Labels are assembled from `InlayHintLabelPart` so the `Sized` segment can carry a lazy linked location.

## Control Flow
The function exits unless `sized_bound` is enabled. It obtains the core `Sized` trait definition when available, iterates generic type or const params, ignores const params, and emits a type hint after each type parameter. If the source has no colon it prefixes `: `; if explicit bounds already exist it appends ` +` and pads right so the hint reads as an inserted leading bound.

## Dependencies
The file depends on famous defs for linking to `core::marker::Sized`, AST generic parameter APIs from `syntax`, and `TryToNav` navigation conversion from the crate.

## Integration Points
This pass is called for generic parameter lists and emits `InlayKind::Type` hints. It can link to the definition of `Sized` when minicore or the real standard library is available.

## Risks
The implementation intentionally models only the implicit `Sized` bound and does not inspect opt-out `?Sized` cases itself in this file, so correctness depends on traversal or semantic context not invoking it for unsupported cases. Hint placement around empty bound lists such as `T:` must stay aligned with parser behavior.

## Test/Build Signals
Tests cover bare generic params, existing colon, existing bounds, and linked-location generation for `Sized`.
