# Research: sources/rust/compiler/rustc_public/src/crate_def.rs

## Purpose
This module defines common stable handles and traits for crate definitions such as functions, traits, types, statics, and other named compiler items.

## Important APIs/data structures
`DefId` is the stable ID wrapper for definitions. `CrateDef` provides `def_id`, names, crate lookup, spans, and tool attributes. `CrateDefType` extends `CrateDef` with type queries. `Attribute` stores a string value plus span. The `crate_def!` and `crate_def_with_ty!` macros generate typed newtype handles and trait impls.

## Control flow
Most methods are thin query wrappers around `with`. `DefId::name`, `trimmed_name`, `parent`, and `span` delegate to the compiler interface. Trait default methods derive behavior from `def_id`. Macros expand handle definitions with `CrateDef` and optionally `CrateDefType`.

## Dependencies
The module depends on public type APIs (`GenericArgs`, `Span`, `Ty`), stable index serialization helpers, crate metadata, symbols, the thread-local marker, and `with`.

## Integration points
Typed handles such as `CrateItem`, `FnDef`, `TraitDef`, `StaticDef`, and many `ty` definitions are built with these macros. MIR, monomorphization, and interface queries rely on `CrateDef` to expose common metadata.

## Risks
The handle wrappers are only meaningful inside the current compiler-interface table. Tool attributes currently note a possible panic for non-tool attributes. Macro-generated implementations can hide semver-sensitive API changes if fields or traits need new behavior.

## Test/build signals
Serialization tests in `tests.rs` cover index-like handles. Additional tests should confirm names, trimmed names, parents, spans, type queries, and attribute lookup through a real compiler run.
