# Research: sources/rust/compiler/rustc_passes/src/check_attr.rs

## Purpose
This file implements late validity checks for attributes after parsing and HIR lowering. It verifies that parsed and unparsed attributes appear on appropriate targets, detects incompatible combinations, emits lints for attributes with no effect, and registers the module-level `check_mod_attrs` query provider.

## Important APIs/Data Structures
- `CheckAttrVisitor<'tcx>` is the main HIR visitor and holds `TyCtxt` plus an abort flag for hard signature errors.
- `check_attributes` is the central per-node dispatcher over `Attribute::Parsed` and `Attribute::Unparsed`.
- `check_one_parsed_attribute` routes each `AttributeKind` to specialized validators.
- `ItemLike` carries item context when a check needs the original HIR item or foreign item marker.
- `ProcMacroKind` classifies function-like, derive, and attribute proc macros and implements `IntoDiagArg`.
- Specialized checks cover inline, proc macros, target features, naked functions, sanitizers, doc attributes, repr hints, diagnostic attributes, `may_dangle`, links, `macro_export`, `rustc_legacy_const_generics`, and export-name/no-mangle conflicts.
- `provide` installs `check_mod_attrs` into `Providers`.

## Control Flow
`check_mod_attrs` creates `CheckAttrVisitor`, visits item-like nodes in a module, separately checks crate-level attributes for the top-level module, and aborts if proc-macro signature checking requested it. The visitor implements many HIR callbacks, maps each node to a `Target`, calls `check_attributes`, then walks children.

For each node, `check_attributes` iterates attributes. Parsed attributes are dispatched through `check_one_parsed_attribute` and then checked for unused lint-style forms. Unparsed attributes are allowed for lint levels or must correspond to known built-ins that are handled elsewhere; unexpected built-ins cause `span_bug!`. After the loop, shared checks validate `repr`, forced inline on closures, and mixed `export_name`/`no_mangle`.

## Dependencies
The file depends on HIR node and visitor APIs, parsed attribute definitions from `rustc_hir::attrs`, attribute parser helpers, built-in attribute maps, diagnostics and lints, feature gating, middle query providers, type inference and trait-selection utilities for proc-macro signature checking, target ABI classification, crate type configuration, spans, symbols, and local `crate::errors`.

## Integration Points
This pass sits between attribute parsing and later semantic/codegen stages. It consumes parsed attribute kinds produced by attribute parsing, visits HIR through `nested_filter::OnlyBodies`, queries type information for proc-macro signatures and constness, emits built-in lints, and contributes the `check_mod_attrs` query provider. It also cross-checks attributes with codegen attributes, lang items, EII declarations, and crate type configuration.

## Risks
The dispatch table is broad and must stay synchronized with `AttributeKind`; an unhandled built-in attribute can trigger a compiler bug. Some checks deliberately avoid duplicate diagnostics because attribute parsing already reports invalid targets, so moving validation between phases can create gaps or duplicates. Proc-macro signature checking performs inference and obligation evaluation and can abort compilation. Exact lint behavior depends on target classification, crate type, edition, feature gates, and whether an attribute was parsed or left unparsed.

## Test/Build Signals
Signals include compiler UI tests for each checked attribute family, lint tests for unused and invalid doc attributes, proc-macro signature diagnostics, repr conflict diagnostics, sanitizer target checks, and mixed export attributes. Build signals include exhaustiveness against current `AttributeKind`, `Target`, HIR visitor, query provider, and trait-selection APIs.
