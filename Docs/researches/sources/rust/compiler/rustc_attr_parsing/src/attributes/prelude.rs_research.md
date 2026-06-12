# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/prelude.rs

## Purpose
Provides a local prelude of common imports for attribute parser implementation modules.

## Important APIs/data structures
It re-exports `AttributeTemplate`, `template`, `AttributeKind`, `Target`, `MethodKind`, spans/symbols, `ThinVec`, parser traits/adapters, contexts, parser argument types, and target-checking policies.

## Control flow
There is no runtime control flow. Parser modules import `super::prelude::*` to reduce boilerplate and keep common type names consistent.

## Dependencies
Re-exports from `rustc_feature`, `rustc_hir`, `rustc_span`, `thin_vec`, `crate::attributes`, `crate::context`, `crate::parser`, and `crate::target_checking`.

## Integration points
Most parser files in this directory depend on this prelude for trait names, context types, symbols, and target policies.

## Risks
Adding broad re-exports can hide module dependencies; removing one can break many parser files.

## Test/build signals
Compilation of all parser modules is the main signal. Import hygiene can be checked by rustc warnings and `cargo check`/bootstrap builds.
