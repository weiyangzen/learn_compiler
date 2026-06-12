# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/setup_rust_fork.sh

## Purpose

`setup_rust_fork.sh` prepares a local rust-lang/rust checkout configured to use the freshly built cg_clif compiler for bootstrap and test-suite runs.

## Important APIs/Data Structures

Important behavior includes exporting `CG_CLIF_FORCE_GNU_AS`, building cg_clif with stdlib path remapping, cloning/checking out rust at the current rustc commit, updating selected submodules, applying stdlib patches, writing `config.toml`, patching bootstrap scripts, and setting `LLVM_BIN_DIR`.

## Control Flow

The script first builds the cg_clif dist, then resets or clones `rust`, checks out the matching commit, prepares submodules, applies cg_clif stdlib patches, writes bootstrap configuration pointing `rustc` to `dist/bin/rustc-clif`, and applies bootstrap workarounds for dep-info and CI commit detection.

## Dependencies

Dependencies include bash, git, rustc/rustup, network access to rust-lang/rust, cg_clif patches, `./y.sh build`, bootstrap `x.py`, and LLVM tools from the pinned toolchain.

## Integration Points

It integrates with `test_bootstrap.sh` and `test_rustc_tests.sh`, providing their shared rust checkout setup.

## Risks

Risks include destructive reset of the local `rust` directory, assumptions about rustc version commits, bootstrap internals changing, patch application conflicts, and platform-specific assembler/linker requirements.

## Test/Build Signals

Signals are a configured `rust/config.toml`, applied patches, exported `LLVM_BIN_DIR`, and subsequent `x.py` build/test commands using `dist/bin/rustc-clif`.
