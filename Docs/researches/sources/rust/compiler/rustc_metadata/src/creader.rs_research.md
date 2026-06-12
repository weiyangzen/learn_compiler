# Research: sources/rust/compiler/rustc_metadata/src/creader.rs

## Purpose

`creader.rs` validates, loads, registers, and post-processes upstream crates and proc-macro libraries. It is the high-level crate-store coordinator over `locator`, metadata blobs, dependency resolution, injected runtime crates, and session compatibility checks.

## Important APIs/data structures

`MetadataLoader` abstracts backend-specific metadata extraction from rlibs and dylibs. `CStore` stores loaded `CrateMetadata`, injected panic runtime, allocator state, resolved extern mappings, unused externs, and load-failure state. `LoadedMacro`, `Library`, `LoadResult`, and `CrateOrigin` model macro payloads, located libraries, prior/new load results, and why a crate is being loaded.

Public methods include `CStore::new`, `from_tcx`, `from_tcx_mut`, `process_extern_crate`, `process_path_extern`, `maybe_process_path_extern`, `postprocess`, `report_session_incompatibilities`, and crate-data accessors.

## Control flow

Extern processing calls `resolve_crate`, which records used `--extern` names, delegates to `maybe_resolve_crate`, and reports `CrateError`s. `maybe_resolve_crate` rejects non-ASCII names, reuses already loaded matching crates by name/hash, otherwise builds a `CrateLocator` and loads normal libraries or proc-macro libraries. Newly loaded crates go through `register_crate`, which interns the stable crate id, resolves transitive dependencies, loads proc-macro symbols when needed, constructs `CrateMetadata`, and stores it in `CStore`.

`postprocess` injects compiler builtins, forced externs, profiler runtime, allocator support, and panic runtime, then reports unused dependencies and known future-incompatibility cases. Separate reporting methods check target modifiers, partial mitigations, and async-drop feature compatibility. Dylib helpers load proc-macro symbols and intentionally leak loaded dynamic libraries.

## Dependencies

This file depends on rustc AST, HIR, session, target, query, proc-macro bridge, filesystem, and synchronization crates. It integrates with `crate::locator`, `crate::rmeta`, and `crate::errors`, plus `libloading` for dynamic libraries.

## Integration points

`CStore` is accessed through `TyCtxt` and feeds query providers with crate metadata. `process_extern_crate` is called from name resolution/lowering paths. `postprocess` prepares the crate graph for dependency-format calculation and linking. Proc-macro loading bridges metadata to `rustc_expand` syntax extensions.

## Risks

Stable crate id collisions and duplicate metadata registration are fatal correctness hazards. Private dependency propagation must match `--extern priv:` semantics. Proc-macro dual host/target loading is subtle and can desynchronize host and target libraries. Dynamic library loading intentionally leaks libraries, so path canonicalization and error reporting must be precise. Injected runtime decisions affect link correctness.

## Test/build signals

Strong signals include `cargo check -p rustc_metadata`, rustc UI tests for crate loading, proc macros, duplicate crates, panic runtimes, allocators, unused dependencies, and cross-target/sysroot loading. Bootstrap tests exercise the real crate graph.
