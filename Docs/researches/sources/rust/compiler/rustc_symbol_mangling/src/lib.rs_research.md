# Research: sources/rust/compiler/rustc_symbol_mangling/src/lib.rs

## Purpose
This is the crate root and policy layer for Rust symbol name computation. It explains the linkage model, registers the `symbol_name` query provider, handles special cases, and dispatches to legacy, v0, hashed, or exportable-function mangling implementations.

## Important APIs/Data Structures
- Public APIs: `symbol_name_for_instance_in_crate`, `provide`, `typeid_for_trait_ref`, and re-exported `mangle_internal_symbol`.
- Query provider: `symbol_name_provider`.
- Core implementation: `compute_symbol_name`.
- Helper: `is_generic`.
- Modules: `export`, `hashed`, `legacy`, `v0`, and public `test`.

## Control Flow
`symbol_name_provider` computes the local-call symbol name and decides whether generic or globally shared instances use an upstream monomorphization or local instantiation. `compute_symbol_name` first handles proc-macro decl statics and `#[rustc_std_internal_symbol]`, then considers wasm import-module forced mangling, explicit `#[export_name]`, and `#[no_mangle]`.

For mangled items, it identifies globally shared functions and generic instances that need instantiating-crate disambiguation. It then chooses the mangling version from the instantiating crate when available, otherwise the defining crate. Exportable functions always use v0 plus an ABI-stable export hash; non-exportable items dispatch to legacy, v0, or hashed mangling. Debug builds assert that the final symbol can be demangled.

## Dependencies
The file depends on HIR `DefKind`, crate IDs, codegen function attributes, monomorphization metadata, query providers, type context, session `SymbolManglingVersion`, and `tracing::debug`.

## Integration Points
This module plugs directly into the rustc query system via `Providers { symbol_name }`. Backends call these names for codegen and linking. It integrates with Cargo metadata disambiguation, wasm import handling, proc macro decl symbols, std internal symbols, exportable function ABI hashes, and PDB-length fallback logic.

## Risks
- Special cases can bypass normal mangling; ordering matters for `export_name`, `no_mangle`, wasm imports, and internal std symbols.
- Instantiating-crate selection is essential for avoiding cross-crate conflicts in generic and globally shared symbols.
- The mangling-version crate choice must stay stable for imported and locally emitted instances.
- Exportable function handling assumes `export::compute_hash_of_export_fn` supports the instance's ABI surface.

## Test/Build Signals
Useful signals include rustc query tests, symbol-mangling UI/run-make tests, wasm import tests, proc macro tests, std/internal symbol tests, and debug demangling assertions in compiler builds.
