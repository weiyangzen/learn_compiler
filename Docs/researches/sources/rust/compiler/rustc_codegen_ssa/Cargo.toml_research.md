# Research: sources/rust/compiler/rustc_codegen_ssa/Cargo.toml

## Purpose

This manifest defines the `rustc_codegen_ssa` crate, the shared codegen abstraction layer used by concrete backends such as LLVM. It declares the crate's edition, version, internal rustc dependencies, external helper crates, and platform-specific dependencies.

## Important APIs and Data Structures

- Package metadata sets `name = "rustc_codegen_ssa"`, `version = "0.0.0"`, and `edition = "2024"`.
- Internal path dependencies include `rustc_abi`, `rustc_middle`, `rustc_session`, `rustc_target`, `rustc_hir`, `rustc_metadata`, `rustc_symbol_mangling`, and related compiler crates.
- External dependencies include archive/object handling, regex/bstr utilities, `serde_json`, `smallvec`, `tempfile`, `thorin-dwp`, tracing, and wasm encoding.
- `object` is configured with selected read/write object format features and `default-features = false`.
- Platform dependencies include `libc` on Unix and `windows` bindings on Windows.

## Control Flow

The file has no runtime control flow. Cargo uses it to resolve and build the codegen-SSA crate and conditionally include target-specific dependencies.

## Dependencies

The manifest depends on the surrounding rustc workspace layout for path dependencies. The dependency set shows that codegen-SSA spans ABI/layout handling, MIR/codegen traits, metadata, archive/object writing, debug packaging, target feature handling, and platform interaction.

## Integration Points

Concrete backends import traits, base logic, target feature helpers, linker/object utilities, and diagnostics from this crate. The LLVM backend files in this work item use `rustc_codegen_ssa` traits and target-feature utilities directly.

## Risks

Dependency feature changes can affect object format support, linker behavior, platform builds, or bootstrap reproducibility. The tidy alphabetical markers imply dependency ordering is checked. Removing a path dependency can break backend modules even if the manifest itself still parses.

## Test and Build Signals

Signals include `cargo`/bootstrap resolution of `rustc_codegen_ssa`, tidy checks for dependency ordering, successful Unix and Windows builds, object/archive format tests, and downstream LLVM backend compilation against the exposed traits.
