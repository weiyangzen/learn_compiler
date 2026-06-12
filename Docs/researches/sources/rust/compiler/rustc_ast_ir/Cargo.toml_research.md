# Research: sources/rust/compiler/rustc_ast_ir/Cargo.toml

## Purpose
This manifest defines the `rustc_ast_ir` crate, a shared utility crate for AST/type-IR-facing definitions and visitor result helpers. It configures optional compiler-internal dependencies behind the `nightly` feature.

## Important APIs/Data Structures
- Package metadata: `name = "rustc_ast_ir"`, `version = "0.0.0"`, `edition = "2024"`.
- Optional dependencies: `rustc_data_structures`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.
- Default feature: `nightly`.
- `nightly` enables all optional rustc-internal dependencies.

## Control Flow
Cargo enables `nightly` by default, which activates derives and symbol APIs used by `src/lib.rs`. Consumers that disable default features get the minimal shared enum and visitor helper functionality without rustc-internal dependency edges.

## Dependencies
All dependencies are path dependencies to sibling rustc crates and are kept in tidy-alphabetical blocks.

## Integration Points
`rustc_ast` re-exports visitor helpers from this crate. The feature split lets similar IR crates share small definitions while avoiding unconditional dependency cycles or unnecessary compiler-internal dependencies.

## Risks
Adding a non-optional dependency can make the crate less reusable and can introduce unwanted dependency edges. Feature names must stay aligned with `cfg(feature = "nightly")` gates in the source files.

## Test/Build Signals
Cargo metadata and tidy checks verify manifest structure. Building with default features validates the rustc-internal configuration; building without default features validates the minimal configuration.
