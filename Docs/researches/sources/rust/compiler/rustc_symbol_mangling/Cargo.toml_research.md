# Research: sources/rust/compiler/rustc_symbol_mangling/Cargo.toml

## Purpose
This manifest declares the `rustc_symbol_mangling` compiler crate, which computes Rust symbol names for codegen, exportable functions, legacy/v0/hashed mangling modes, and symbol-name test hooks.

## Important APIs/Data Structures
- Package metadata: `name = "rustc_symbol_mangling"`, `version = "0.0.0"`, `edition = "2024"`.
- External crates include `punycode`, `rustc-demangle`, and `tracing`.
- Internal compiler dependencies include `rustc_abi`, `rustc_data_structures`, `rustc_hashes`, `rustc_hir`, `rustc_middle`, `rustc_session`, and `rustc_span`.

## Control Flow
Cargo uses this manifest to compile the crate and link it with the compiler dependency graph. The tidy comments mark the alphabetized dependency section expected by rustc repository tooling.

## Dependencies
The dependency list mirrors the implementation needs: HIR/DefId access, type context and instances, stable hashing, ABI details, session options, span symbols, punycode encoding for v0 identifiers, demangling validation, and tracing diagnostics.

## Integration Points
The crate is integrated into rustc query providers through `rustc_symbol_mangling::provide`. It sits between middle-end type/instance information and backend symbol emission.

## Risks
- Dependency ordering is guarded by tidy comments.
- Changing crate versions or dependencies can affect bootstrap and rustc workspace builds.
- Removing `rustc-demangle` would break debug validation of generated symbols.

## Test/Build Signals
The main signal is successful workspace compilation of `rustc_symbol_mangling`. Additional signals come from rustc symbol-mangling UI/run-make tests and any tidy check that validates dependency ordering.
