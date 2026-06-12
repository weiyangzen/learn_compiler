# Research: sources/rust/compiler/rustc_hir/src/attrs/data_structures.rs

## Purpose

This file defines the HIR-facing representation of parsed built-in inert attributes. It is the central data model used after raw AST attributes have been parsed into compiler-meaningful forms such as `#[repr]`, `#[doc]`, `#[link]`, stability attributes, diagnostic attributes, and many `rustc_*` internal controls. Most types derive `Encodable`, `Decodable`, `StableHash`, and `PrintAttribute`, showing that these structures are intended to survive query boundaries, metadata serialization, incremental hashing, and HIR pretty-printing.

## Important APIs/Data Structures

The main API is `AttributeKind`, a large enum whose variants encode every parsed attribute payload. Supporting structures include `ReprAttr`, `IntType`, `InlineAttr`, `OptimizeAttr`, `Deprecation`, `DeprecatedSince`, `DocAttribute`, `LinkEntry`, `NativeLibKind`, `CrateType`, `RustcAutodiff`, and diagnostic-related directive payloads imported from `attrs::diagnostic`. Helper methods provide semantic checks: `InlineAttr::always`, `OptimizeAttr::do_not_optimize`, `Deprecation::is_in_effect`, `CrateType::all`, `CrateType::all_stable`, `CrateType::has_metadata`, `NativeLibKind::{has_modifiers,is_statically_included,is_dllimport}`, and `RustcAutodiff` activity/source predicates.

## Control Flow

The file is mostly declarative. Runtime behavior is limited to small classification/conversion functions, custom encoding for `DocAttribute`, and formatting/diagnostic conversion implementations. `DocAttribute::encode` intentionally filters `doc(inline)` entries while preserving other doc payloads. `CrateType::try_from`, `Display`, and `IntoDiagArg` form the conversion path from parsed symbol to compiler enum to diagnostics.

## Dependencies

It depends on AST attribute data, `rustc_span` identifiers/spans/symbols, ABI layout types, target sanitizer sets, diagnostic argument traits, stability types, autodiff AST helpers, and `thin_vec`. `rustc_macros` supplies derive macros for serialization, stable hashing, and attribute printing.

## Integration Points

`AttributeKind` is re-exported by `attrs/mod.rs`, consumed by attribute lookup macros, queried by later compiler passes, and classified for metadata persistence in `encode_cross_crate.rs`. Codegen-facing variants carry link, ABI, inline, target-feature, sanitizer, and MIR controls. Rustdoc-facing variants carry doc comments, doc configuration, link-section visibility, and non-exhaustiveness information.

## Risks

Adding or changing variants affects parsing, metadata encoding, stable hashing, pretty-printing, and cross-crate visibility. The custom `DocAttribute` encoder has a FIXME around `doc(inline)` filtering, so behavior may be surprising. Many variants encode spans and unstable compiler internals; incorrect `StableHash` or `Encodable` behavior can break incremental or cross-crate compilation. The `MustNotSupend` spelling is part of the API surface and should not be casually renamed.

## Test/Build Signals

Useful signals include building `rustc_hir`, metadata round-trip tests, rustdoc tests for `#[doc]`, compile tests for attribute parsing, incremental compilation tests for stable hashing, and codegen tests for link/ABI/inline/target-feature variants. Changes should also be checked against tidy constraints because `AttributeKind` and `encode_cross_crate` use alphabetical marker comments.
