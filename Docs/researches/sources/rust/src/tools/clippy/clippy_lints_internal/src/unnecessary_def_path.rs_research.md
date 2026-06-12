# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/unnecessary_def_path.rs

## Purpose
This lint discourages internal `PathLookup` constants for items that already have rustc diagnostic items or language items, because those lookup mechanisms are more stable and cheaper than def-path matching.

## Important APIs/Data Structures
The pass is `UnnecessaryDefPath` for `UNNECESSARY_DEF_PATH`. It reconstructs a `Vec<Symbol>` path from macro-generated `PathLookup::new` calls and uses `PathNS` to distinguish type, value, and macro namespaces.

## Control Flow
`check_expr` matches calls to `PathLookup::new`, peels reference operators from the path argument, and determines which macro expanded the expression: `type_path`, `value_path`, or `macro_path`. It const-evaluates each path segment symbol, runs `lookup_path`, then emits help if the resolved `DefId` has a diagnostic name or language item.

## Dependencies
It depends on `internal_paths::PATH_LOOKUP_NEW`, `clippy_utils::paths::lookup_path`, `peel_ref_operators`, `MaybeQPath`, rustc const evaluation, and lang-item iteration.

## Integration Points
Registered as a late pass in `lib.rs`. It directly monitors definitions like those in `internal_paths.rs` and nudges maintainers toward diagnostic-item APIs where possible.

## Risks
The code panics if a macro path segment cannot be resolved to a symbol constant, assuming well-formed macro expansion. Some path lookups may be intentionally retained for uniform internal checking.

## Test/Build Signals
Tests should cover type and value path macros for items with diagnostic names, lang items, and paths with no replacement so false positives are avoided.
