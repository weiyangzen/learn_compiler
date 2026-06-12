# Research: sources/rust/src/tools/rust-analyzer/crates/macros/Cargo.toml

## Purpose
This manifest defines the `macros` proc-macro crate used by rust-analyzer. It provides derive macros for type folding/visiting and fixture upmapping.

## Important APIs and Data Structures
The library is marked `proc-macro = true`. Source-level exported derives include `TypeFoldable`, `TypeVisitable`, `GenericTypeVisitable`, and `UpmapFromRaFixture`.

## Control Flow
Cargo compiles this crate as a procedural macro dynamic library. It uses workspace package metadata but pins direct macro dependencies with ordinary version strings.

## Dependencies
The crate depends on `proc-macro2`, `quote`, `syn`, and `synstructure`. These support parsing derive input, generating tokens, and traversing structs/enums by variant and field.

## Integration Points
Other rust-analyzer crates use these derives in their type-system and fixture code. Because proc macros run during compilation, failures surface in dependent crates rather than at runtime.

## Risks
Upgrading `syn` or `synstructure` can affect generated code and accepted attribute parsing. Proc macro crates are sensitive to path changes in generated token streams because they refer to crates like `rustc_type_ir`, `hir_ty`, and `ide_db`.

## Test/Build Signals
Workspace builds and tests of dependent crates validate this manifest. A direct `cargo test -p macros` mainly checks compilation; meaningful behavior is tested through crates that expand these derives.
