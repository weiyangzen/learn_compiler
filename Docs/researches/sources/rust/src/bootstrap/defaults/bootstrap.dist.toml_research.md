# Research: sources/rust/src/bootstrap/defaults/bootstrap.dist.toml

## Purpose
This default profile targets users and distribution maintainers building Rust from source for installation or distribution.

## Important APIs/Data Structures
The `[build]` table sets `build-stage`, `test-stage`, and `doc-stage` to `2`, and enables `extended`. `[llvm]` sets `download-ci-llvm = false`; `[gcc]` sets `download-ci-gcc = false`. `[rust]` sets `channel = "auto-detect"`, `download-rustc = false`, `llvm-bitcode-linker = true`, and `remap-debuginfo = true`. `[dist]` sets `compression-profile = "balanced"`.

## Control Flow
`bootstrap.py` uses this profile automatically for non-git source distributions without an explicit profile, or when selected by `profile = "dist"` or alias `user`.

## Dependencies
It depends on bootstrap config keys for staged builds, LLVM/GCC source builds, rust channel handling, bitcode linker, debuginfo remapping, and dist compression.

## Integration Points
The profile integrates with source tarball builds, distribution packaging, install workflows, stage2 validation, and reproducible build settings.

## Risks
Stage2 builds and source-built LLVM/GCC are slower but appropriate for distributions. If used by day-to-day contributors, it may do much more work than needed. Reproducibility-related settings must remain aligned with distro expectations.

## Test/Build Signals
Signals include successful `x.py build/test/doc/dist` at stage 2, no CI LLVM/GCC download, reproducible debuginfo remapping, and balanced dist compression output.
