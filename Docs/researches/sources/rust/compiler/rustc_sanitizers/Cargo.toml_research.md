# Research: sources/rust/compiler/rustc_sanitizers/Cargo.toml

## Purpose

This manifest defines the `rustc_sanitizers` compiler crate. The crate centralizes sanitizer support exposed to rustc, with the listed source subset showing LLVM CFI and KCFI type metadata identifier generation.

## Important APIs and Data Structures

- Package metadata declares `name = "rustc_sanitizers"`, `version = "0.0.0"`, and `edition = "2024"`.
- Dependencies include `bitflags` for type-id option flags and `twox-hash` for KCFI hashing.
- Internal compiler dependencies include `rustc_abi`, `rustc_data_structures`, `rustc_hir`, `rustc_middle`, `rustc_span`, `rustc_target`, and `rustc_trait_selection`.
- `tracing` supports instrumentation in type-id generation and transform paths.

## Control Flow

Cargo uses this manifest to build the sanitizer crate and resolve its local compiler-crate dependencies. The source code exposes `cfi` and `kcfi` modules from `src/lib.rs`; those modules use the dependency set for ABI classification, type inspection, type folding, trait-object construction, stable naming, and hashing.

## Dependencies

The dependency list mirrors the implementation needs of CFI/KCFI type-id generation. `rustc_middle` supplies `TyCtxt`, `Instance`, and type-folding APIs. `rustc_target` supplies `FnAbi` and passing modes. `rustc_abi` supplies canonical ABI and integer layout information. `rustc_trait_selection` is required for trait-object and vtable-safe method analysis. `rustc_data_structures` supplies fast maps and base-N encoding helpers.

## Integration Points

The manifest makes `rustc_sanitizers` available as a compiler workspace crate. Code generation or sanitizer instrumentation code can depend on its public `cfi` and `kcfi` modules to compute type metadata identifiers.

## Risks

The dependency set is compiler-internal and version-locked to the rustc workspace. Removing a dependency can break sanitizer backends in non-obvious ways because type-id construction spans ABI, type, HIR, and trait-selection layers. The tidy alphabetical comments imply dependency ordering is checked by repository tooling.

## Test and Build Signals

Build signals are successful workspace compilation of `rustc_sanitizers` and tidy acceptance of dependency ordering. Functional signals come from sanitizer tests that exercise CFI/KCFI codegen, cross-language type-id compatibility, and KCFI hash generation.
