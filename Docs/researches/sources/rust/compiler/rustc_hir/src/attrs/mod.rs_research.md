# Research: sources/rust/compiler/rustc_hir/src/attrs/mod.rs

## Purpose

This module is the public entry point for HIR parsed attribute support. It re-exports parsed attribute data structures, the cross-crate encoding policy enum, and the pretty-printing trait, while hiding implementation modules except for diagnostic payload types.

## Important APIs/Data Structures

The module exports `data_structures::*`, `EncodeCrossCrate`, and `PrintAttribute`. It defines the generic `HasAttrs<'tcx, Tcx>` trait, allowing different ID types to supply an attribute slice without making `rustc_hir` depend on `rustc_middle`. It also defines the exported `find_attr!` macro for pattern-matching parsed attributes in slices or by querying a `tcx`/ID pair.

## Control Flow

`find_attr!` has three usage paths: crate-root lookup through `tcx.hir_krate_attrs()`, ID lookup through `HasAttrs::get_attrs`, and direct slice iteration. The direct form loops over attributes, imports `AttributeKind::*` for ergonomic patterns, matches only `Attribute::Parsed`, ignores `Attribute::Unparsed`, and returns `Some(expr)` on the first match or `None` otherwise. Boolean forms are implemented by checking `is_some()`.

## Dependencies

The module depends on its sibling modules `data_structures`, `diagnostic`, `encode_cross_crate`, and `pretty_printing`. The macro refers to `rustc_hir::Attribute`, `rustc_hir::attrs::AttributeKind`, and the local `HasAttrs` trait.

## Integration Points

Concrete `HasAttrs` implementations live outside this crate, in `rustc_middle`, so compiler passes can call `find_attr!(tcx, def_id, Pattern)` without manually fetching attribute slices. The macro is a convenience layer over the parsed `AttributeKind` model defined in `data_structures.rs`.

## Risks

Macro hygiene and type assumptions are important: the direct list form coerces each item to `&rustc_hir::Attribute`, so callers must pass compatible slices. The macro deliberately ignores unparsed attributes, so it should only be used where parsed built-in inert attributes are expected. Pattern matching against `AttributeKind` variants couples callers to the enum shape.

## Test/Build Signals

Compiler builds catch macro expansion and path issues. Attribute lookup behavior is best covered by callers' UI and query tests, especially cases using crate-root attributes, `DefId`/`HirId` lookups, guarded patterns, and expression-returning matches.
