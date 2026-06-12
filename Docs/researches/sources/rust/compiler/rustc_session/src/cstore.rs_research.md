# Research: sources/rust/compiler/rustc_session/src/cstore.rs

## Purpose

This file defines the crate-store interface and several metadata boundary types used to describe external crates, native libraries, foreign modules, DLL imports, and untracked session state.

## Important APIs/Data Structures

`CrateSource` records optional dylib, rlib, rmeta, and sdylib interface paths. `CrateDepKind` distinguishes macros-only, conditional, and unconditional dependencies. `LinkagePreference` records static or dynamic requirements.

`NativeLib` stores linked native library metadata, including kind, name, optional filename, cfg, foreign module, verbatim flag, and DLL imports. `DllImport`, `DllImportSymbolType`, and `DllCallingConvention` model Windows import details. `ForeignModule` records foreign item IDs and ABI.

`ExternCrate` and `ExternCrateSource` describe why a crate was loaded and how direct it is. `CrateStore` exposes metadata lookup methods for foreign definitions and crate identity. `Untracked` holds the crate store plus source spans, definitions, and stable crate IDs behind synchronization wrappers.

## Control Flow

Most code is data definitions. Small helpers include `CrateSource::paths`, `CrateDepKind::macros_only`, `NativeLib::has_modifiers`, `NativeLib::wasm_import_module`, `DllImport::ordinal`, `DllImport::is_missing_decorations`, `ExternCrate::is_direct`, and `ExternCrate::rank`.

`ExternCrate::rank` creates an ordering preference for direct extern crates and shorter dependency paths.

## Dependencies

The file depends on `rustc_abi`, `rustc_data_structures::sync`, HIR attributes and def IDs, definitions, serialization/stable-hash macros, spans, symbols, and `std::any::Any` for downcasting.

## Integration Points

Crate loading and metadata consumers use `CrateStore` to access external def paths and stable crate IDs. Link and metadata phases use `NativeLib`, `ForeignModule`, and DLL import structures. Incremental compilation depends on stable hashes of these boundary types.

## Risks

The `CrateStore` trait comment warns against expanding it because query-driven access is preferred. Methods with untracked semantics can break incremental compilation if used after the intended phase. Native library and DLL data must remain serializable and stable-hash-compatible for metadata and incremental use.

## Test/Build Signals

No local tests are present. Derive macros for encoding/decoding/stable hashing provide build-time validation. Integration behavior is covered by crate-loading, metadata, and linking tests elsewhere.
