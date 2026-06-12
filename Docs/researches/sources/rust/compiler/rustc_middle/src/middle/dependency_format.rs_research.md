# Research: sources/rust/compiler/rustc_middle/src/middle/dependency_format.rs

## Purpose
This file defines the data model for crate dependency linkage formats across produced crate types.

## Important APIs/Data Structures
`DependencyList` is an `IndexVec<CrateNum, Linkage>`, mapping crate numbers to linkage decisions. `Dependencies` is an `FxIndexMap<CrateType, DependencyList>`, mapping each output crate type to its dependency list. `Linkage` enumerates `NotLinked`, `IncludedFromDylib`, `Static`, and `Dynamic`.

## Control Flow
There is no executable logic. The file only declares serializable/stable-hashable linkage data types.

## Dependencies
It depends on `CrateNum`, `IndexVec`, `CrateType`, `FxIndexMap`, and rustc encode/decode/stable-hash derives.

## Integration Points
The provider for the `dependency_formats` query fills these structures. Linker selection, metadata, and crate-output planning consume them to decide whether upstream crates are statically linked, dynamically linked, included from a dylib, or omitted.

## Risks
The comment notes that the type logically belongs near rustc metadata but remains here to avoid a circular dependency. Any change to `Linkage` affects query hashing and metadata consumers. Wrong linkage decisions produce link failures or duplicate crate contents.

## Test/Build Signals
Builds producing `rlib`, `dylib`, `cdylib`, and mixed dependency graphs validate behavior. Encode/decode derives are build signals for query persistence and metadata. Linker integration tests are the most important runtime signal.
