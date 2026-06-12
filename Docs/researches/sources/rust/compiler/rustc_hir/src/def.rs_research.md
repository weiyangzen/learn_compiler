# Research: sources/rust/compiler/rustc_hir/src/def.rs

## Purpose

This file defines the HIR-level taxonomy for definitions, namespaces, name-resolution results, constructors, macro kinds, non-macro attributes, partial path resolution, and lifetime resolution. It is the central vocabulary used to describe what a Rust name resolved to.

## Important APIs/Data Structures

Key types are `DefKind`, `Res<Id>`, `Namespace`, `PartialRes`, `LifetimeRes`, `PerNS<T>`, `CtorOf`, `CtorKind`, `MacroKinds`, and `NonMacroAttrKind`. `DefKind` provides description, article, namespace, `DefPathData` conversion, and classification methods such as `is_assoc`, `is_module_like`, `is_adt`, `is_fn_like`, `has_generics`, `has_codegen_attrs`, and `is_typeck_child`. `Res` provides `def_id`, `opt_def_id`, module lookup, descriptions, namespace matching, ID mapping, macro-kind extraction, and pattern-position checks.

## Control Flow

Most control flow is exhaustive matching over definition or resolution variants. `DefKind::def_path_data` maps namespaced definitions into `DefPathData`, panicking if a required name is absent. `PartialRes` tracks a resolved base plus unresolved associated segments, with `Res::Err` normalizing unresolved segment count to zero. `PerNS` offers namespace-indexed access and iteration across value, type, and macro namespaces.

## Dependencies

The file depends on AST node IDs and variant data, HIR safety and primitive/lifetime types, `DefId`/`LocalDefId`, macro hygiene `MacroKind`, diagnostic argument conversion, unordered maps, and `definitions::DefPathData`.

## Integration Points

Name resolution produces `Res` and `PartialRes`; lowering and type checking consume them. `DefKind` must stay synchronized with `definitions.rs`'s `DefPathData` for stable identity construction. Diagnostic code uses `descr`, `article`, and `IntoDiagArg` implementations. Rustdoc link resolution uses `DocLinkResMap`.

## Risks

Adding a `DefKind` requires auditing many exhaustive matches and the `DefPathData` mapping. Misclassifying namespaces can break name resolution or diagnostics. `def_id()` panics on non-definition resolutions, so callers should prefer `opt_def_id` when resolution may be local, primitive, or erroneous. `has_generics` and `has_codegen_attrs` encode query eligibility assumptions that can cause query misuse if wrong.

## Test/Build Signals

Compiler builds catch exhaustive-match omissions. Name-resolution UI tests, diagnostics for item descriptions, rustdoc link tests, pattern resolution tests, and query tests around generics/codegen attributes are useful signals. Any `DefKind`/`DefPathData` change should be paired with stable hashing and incremental compilation checks.
