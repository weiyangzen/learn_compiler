# Research: sources/rust/src/tools/clippy/clippy_lints/src/serde_api.rs

## Purpose
Implements `SERDE_API_MISUSE`, currently checking for `serde::de::Visitor` impls that define `visit_string` without also defining `visit_str`.

## Important APIs/Data Structures
The pass inspects HIR `ItemKind::Impl` with a trait reference. It tracks whether impl items named `visit_str` and `visit_string` appear and records their definition spans.

## Control Flow
`check_item` matches trait impls, resolves the trait def id, verifies it matches `paths::SERDE_DE_VISITOR`, scans item names, and emits on `visit_string` if `visit_str` is absent.

## Dependencies
Uses Clippy path matching for serde, rustc HIR impl item data, item-name/span queries, symbols, and simple diagnostics.

## Integration Points
Late item lint tied to serde's visitor trait API. It does not inspect method bodies or signatures.

## Risks
Path matching must track serde crate path changes. The lint assumes serde semantics where `visit_str` should accompany `visit_string`.

## Test/Build Signals
Tests should cover visitor impls with both methods, only `visit_string`, only `visit_str`, unrelated traits with same method names, imports/renames, and macro-generated impls.
