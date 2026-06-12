# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/option_option.rs

## Purpose
This helper detects type positions using `Option<Option<T>>`, recommending a flatter design or custom enum where three states are required.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id) -> bool`. It inspects the outer `Option` diagnostic item and the first generic type argument.

## Control Flow
If the current path resolves to `Option` and the first generic type argument also resolves to the same `Option` definition, the helper emits `OPTION_OPTION` with a help message naming the inner option snippet.

## Dependencies
It uses `qpath_generic_tys`, `MaybeResPath`, source snippets, rustc `DefId`, and the parent lint declaration.

## Integration Points
The parent `Types` pass invokes it for path types outside bodies when type changes are allowed.

## Risks
The lint can be a false positive when all three states are meaningful. It does not inspect semantic use and therefore gives guidance rather than a concrete replacement.

## Test/Build Signals
Tests should cover direct and imported `Option`, aliases, non-nested options, public API suppression, and custom enums as suggested alternatives. Build risk is low.
