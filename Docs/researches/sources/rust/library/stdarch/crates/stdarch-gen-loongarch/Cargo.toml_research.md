# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/Cargo.toml

## Purpose
This manifest defines the `stdarch-gen-loongarch` generator crate. The crate is a small Rust package used to generate LoongArch intrinsic metadata and wrappers from LoongArch header/spec inputs.

## Important APIs/Data Structures
- `[package]` names the crate `stdarch-gen-loongarch`, sets version `0.1.0`, lists LoongArch maintainers as authors, and opts into Rust edition `2024`.
- `[dependencies]` contains a single dependency, `rand = "0.8.5"`, which indicates the generator or generated-test path uses randomized values or sampling support.
- There are no binary, library, feature, workspace, profile, or build-script declarations in this file; Cargo relies on conventional crate layout.

## Control Flow
Cargo reads this file before compiling or running the generator. The manifest selects the 2024 edition parser and resolver behavior for this crate's source, fetches/builds `rand`, and uses the default target discovery rules for the crate. The LASX spec header comment shows this package is invoked with `cargo run -p stdarch-gen-loongarch -- crates/stdarch-gen-loongarch/lasxintrin.h`, with `OUT_DIR` set by the caller.

## Dependencies
- Cargo package manager and workspace package selection through `-p stdarch-gen-loongarch`.
- Rust edition `2024` support in the toolchain.
- Crate dependency `rand` version `0.8.5` and its transitive dependencies.
- The generator's runtime inputs, such as LoongArch intrinsic headers and spec files, are not declared in this manifest but are required by the generator workflow.

## Integration Points
The package name is the workspace-facing handle used by `cargo run -p stdarch-gen-loongarch`. The manifest sits beside LoongArch spec files such as `lasx.spec`, so the generator crate is the bridge between checked-in LoongArch intrinsic descriptions and generated stdarch source or tests. The absence of custom manifest targets means integration depends on the conventional source tree and workspace membership outside this file.

## Risks
- Edition `2024` requires a sufficiently new Rust toolchain; older bootstrap or local toolchains will fail before generator code runs.
- `rand = "0.8.5"` is not pinned with an exact `=` requirement in this manifest, so Cargo may select compatible patch releases according to the lockfile and workspace policy.
- The manifest does not document required input files, output directory expectations, or generated artifacts; those contracts live in source/spec comments and invocation scripts.
- No features are exposed to isolate deterministic generation from randomized test-data behavior if the generator uses `rand` for emitted tests.

## Test/Build Signals
The first build signal is whether `cargo run -p stdarch-gen-loongarch -- <header>` resolves this package and compiles it with edition `2024`. A successful generator run should also honor `OUT_DIR` and consume the LoongArch header/spec inputs without manifest-level target configuration. Since this file has no tests of its own, failures usually surface as Cargo resolution, edition compatibility, or generator runtime errors.
