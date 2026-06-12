# Research: sources/rust/compiler/rustc_codegen_cranelift/.github/workflows/abi-cafe.yml

## Purpose
This GitHub Actions workflow runs abi-cafe compatibility testing for `rustc_codegen_cranelift` across several operating systems and target triples.

## Important APIs/data structures
The workflow is named `Abi-cafe` and triggers on `push` and `pull_request`. It defines one matrix job, `abi_cafe`, with OS and `TARGET_TRIPLE` combinations for Linux, macOS, and Windows MSVC, with Windows GNU commented out due to hangs.

## Control flow
Each matrix job checks out the repository, optionally prints CPU features, frees disk space on Linux, caches `build/cg_clif`, optionally sets the MinGW host, builds with `./y.sh build --sysroot none`, and runs `./y.sh abi-cafe` with the target triple in the environment.

## Dependencies
It depends on GitHub Actions runners, `actions/checkout@v6`, `actions/cache@v5`, the repository's `y.sh` script, the `free-disk-space.sh` helper on Linux, rustup for host adjustment, and abi-cafe support in the build system.

## Integration points
The workflow validates ABI behavior independently from the main test workflow. Cache keys include runner OS, target triple, `rust-toolchain`, and Cargo lockfiles to speed repeated builds.

## Risks
The matrix includes platform-specific runner labels that can change availability. Linux cleanup is destructive but scoped to hosted runners through an environment variable. The commented Windows GNU target indicates an unresolved hang, leaving that ABI combination uncovered.

## Test/build signals
Passing jobs indicate cg_clif builds without a sysroot and passes abi-cafe for each enabled target. Failures usually point to ABI mismatches, platform setup drift, cache corruption, or disk-space issues on Linux.
