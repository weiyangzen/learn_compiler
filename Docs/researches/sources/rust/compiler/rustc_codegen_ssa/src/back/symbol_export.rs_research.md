# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/symbol_export.rs

## Purpose
`symbol_export.rs` provides query implementations and naming helpers that decide which Rust, C ABI, generic, allocator, TLS, wasm import, and target-special symbols are visible outside a crate. It is the source of truth for symbol export levels consumed by LTO and final linking.

## Important APIs/Data Structures
- `crates_export_threshold()` returns the strictest `SymbolExportLevel` needed by a crate's output types.
- Query providers include `reachable_non_generics_provider`, `exported_non_generic_symbols_provider_local`, `exported_generic_symbols_provider_local`, upstream monomorphization providers, `is_unreachable_local_definition_provider`, and `wasm_import_module_map`.
- `provide()` registers local and extern query providers into `rustc_middle::util::Providers`.
- `allocator_shim_symbols()` yields mangled allocator shim names and their export kinds.
- `symbol_name_for_instance_in_crate()`, `linking_symbol_name_for_instance_in_crate()`, and `exporting_symbol_name_for_instance_in_crate()` compute names for local/upstream instances and platform-specific link/export contexts.
- `extend_exported_symbols()` adds AMDHSA GPU kernel descriptor symbols.
- `escape_symbol_name()` quotes or rejects user-provided symbols depending on target support.

## Control Flow
Reachable non-generic export computation starts from `tcx.reachable_set(())`, filters to functions/statics/associated functions with concrete, non-inline-required instances, treats statically included FFI items specially, and records `SymbolExportInfo` with level, text/data/TLS kind, `used`, and rustc-internal flags. The non-generic provider then adds TLS shims, foreign item aliases, and target entry symbol exports before sorting for stable incremental hashes.

Generic export computation walks partitioned mono items when the crate exports generics. It keeps externally linked, visible, downstream-instantiable generic functions, drop glue, and async drop glue symbols, honoring `share_generics` and `inline(never)` rules. Upstream monomorphization providers index exported generic symbols from dependencies and choose a deterministic provider crate by stable crate id.

Naming helpers first compute undecorated Rust symbol names, then adjust them for linker context. Windows x86/arm64ec decorations account for calling convention and argument byte count. Emulated TLS symbols are rewritten with `__emutls_v.`. AMDHSA GPU kernels add `.kd` descriptor exports. Wasm import module mapping records `#[link(wasm_import_module = "...")]` module names for foreign items.

## Dependencies
- HIR definitions, codegen attributes, reachability, mono item partitioning, type context, and exported symbol types from rustc middle layers.
- Symbol mangling through `rustc_symbol_mangling`.
- Target ABI data from `rustc_abi` and `rustc_target`.
- Allocator shim definitions from `rustc_ast::expand::allocator` and `crate::base::allocator_shim_contents`.
- `UnordMap` and `DefIdMap` data structures for stable query results.

## Integration Points
- `linker.rs` consumes export symbol lists and symbol names when writing export files, version scripts, and `symbols.o` references.
- `lto.rs` consumes exported symbol queries to preserve required symbols through LTO internalization.
- Codegen backends use symbol naming and export information when setting linkage/visibility in generated objects.
- Wasm imports, emutls, Windows decoration, AMDHSA kernel descriptors, allocator shims, and proc-macro declarations are all target or feature integration surfaces.

## Risks
- Export thresholds are ABI-critical; exporting too little causes link/runtime failures, while exporting too much leaks implementation symbols and weakens dylib boundaries.
- Generic sharing depends on visibility, linkage, downstream-instantiability, and stable ordering; mistakes can create duplicate or missing monomorphizations.
- Windows decorated names require correct ABI and argument-size calculation, especially on x86 and arm64ec.
- Emscripten cannot export data symbols in the same way as other targets, so static exports are deliberately downgraded.
- `escape_symbol_name()` fatals on XCOFF and NVPTX for unsupported escaping; callers must validate or avoid such symbols on those targets.

## Test/Build Signals
- Query-level signals include stable incremental hashes and deterministic exported symbol ordering.
- Link tests should cover dylib, cdylib, staticlib, proc-macro, executable, allocator, TLS, and generic-sharing cases.
- Platform tests should inspect Windows decorated exports, wasm import modules, emutls symbol names, and AMDHSA `.kd` exports.
- LTO tests should verify that symbols selected here remain available after ThinLTO or fat LTO.
