# Research: sources/rust/src/librustdoc/passes/stripper.rs

## Purpose
This file provides shared folder utilities for rustdoc stripping passes: removing private items, removing impls that reference stripped items, and removing private imports.

## Important APIs/Data Structures
`Stripper` removes private clean items while collecting retained `ItemId`s. `ImplStripper` filters impl blocks against the retained set and cache visibility. `ImportStripper` removes private or hidden imports. `is_item_reachable` chooses exported versus reachable effective visibility depending on output format.

## Control Flow
`Stripper::fold_item` pattern-matches clean item kinds, drops unreachable local exported item kinds, strips private struct fields into placeholders, strips unreachable modules while recursing without updating retained, removes placeholder impl items, and fast-returns for traits, trait impls, and variant fields with inherited visibility. `ImplStripper` removes empty undocumented inherent impls, inherent impls with only private items, and impls whose `for` type, trait, or trait generics reference stripped items. `ImportStripper` removes hidden imports and non-public import/extern-crate items.

## Dependencies
The module depends on clean item structures, `DocFolder`, `strip_item`, `Cache`, `RustdocEffectiveVisibilities`, `inherits_doc_hidden`, `TyCtxt`, and rustc `Visibility`.

## Integration Points
`strip_private.rs`, `strip_hidden.rs`, and `strip_priv_imports.rs` compose these utilities. Output-format flags allow HTML and JSON to preserve different reachable surfaces.

## Risks
Retained-set updates must be suppressed during stripped-module recursion or impl filtering becomes inaccurate. JSON output exceptions are subtle because public API shape can require non-exported items. Incorrect impl filtering can either leak stripped types or hide useful trait implementations.

## Test/Build Signals
No unit tests are present. This file is covered indirectly by every rustdoc pass pipeline test involving privacy, hidden docs, imports, impls, and JSON output.
