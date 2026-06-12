# Research: sources/rust/compiler/rustc_middle/src/infer/mod.rs

## Purpose
This module file exposes the inference support surface currently present in this subset by publishing the `canonical` submodule.

## Important APIs/Data Structures
The only API is `pub mod canonical;`, which makes the canonical-query aliases, response types, region constraints, certainty enum, and `CanonicalParamEnvCache` available as `rustc_middle::infer::canonical`.

## Control Flow
There is no runtime control flow. The file participates in Rust module resolution by linking the `infer` module declared in `lib.rs` to `infer/canonical.rs`.

## Dependencies
Its only dependency is the sibling `canonical.rs` source file. It indirectly connects the crate root to `rustc_type_ir` canonicalization types and rustc_middle type-inference utilities through that module.

## Integration Points
`lib.rs` publishes `pub mod infer`, and this file then publishes `canonical`. Callers elsewhere in rustc use the path `crate::infer::canonical` or `rustc_middle::infer::canonical` to reach canonical query infrastructure.

## Risks
Because this is a single-module export, moving or renaming `canonical.rs` would break public paths. Any new inference submodules must be explicitly added here to become visible through `rustc_middle::infer`.

## Test/Build Signals
Compilation validates the module path and source file presence. Import tests or downstream rustc crates referencing `rustc_middle::infer::canonical` provide the practical signal that this module export remains stable.
