# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/backend.rs

## Purpose
This file defines the top-level codegen backend interface and the associated backend object/value type family used by rustc_codegen_ssa.

## Important APIs/data structures
`BackendTypes` declares associated types for functions, basic blocks, funclets, values, types, function signatures, and debug metadata. `CodegenBackend` defines backend lifecycle hooks such as `name`, `init`, `target_config`, `supported_crate_types`, `metadata_loader`, `provide`, `target_cpu`, `codegen_crate`, `join_codegen`, `link`, and reporting methods. `ExtraBackendMethods` adds allocator codegen, codegen-unit compilation, and parallel-safety support.

## Control flow
The compiler initializes a backend, asks it for target configuration and query providers, invokes `codegen_crate`, joins ongoing codegen through `join_codegen`, and links compiled modules through `link`. Defaults cover supported crate types, metadata loading, link implementation, ThinLTO support, and optional reporting.

## Dependencies
Dependencies include rustc session/config, metadata loading, dependency graph work products, crate information, compiled modules, archive/link support, target configuration, allocator metadata, and write backend methods.

## Integration points
All other trait files depend on `BackendTypes`. Backend crates implement `CodegenBackend` and `ExtraBackendMethods` to plug into rustc. The default `link` calls `back::link::link_binary` with the archive builder and backend name.

## Risks
The `Box<dyn Any>` returned by `codegen_crate` must match `join_codegen` expectations. Defaults can be too optimistic for alternative backends, especially supported crate types, ThinLTO, float reliability, zstd, and parallel safety. Incorrect associated type consistency breaks generic codegen.

## Test/build signals
Signals include backend smoke tests, crate type tests, incremental work product tests, linking tests, `--print` output tests, metadata loading tests, and parallel codegen stress tests.
