# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/abi_test.rs

## Purpose
This build-system command runs ABI compatibility testing through `abi-cafe`.

## Important APIs/Data Structures
The public API is `run() -> Result<(), String>`. It supports only `--help`, clones `https://github.com/Gankra/abi-cafe.git`, copies `rust-toolchain`, builds a backend argument pointing at `target/debug/librustc_codegen_gcc.so`, and runs abi-cafe with Rust/Rust-GCC and Rust-GCC/C pair sets.

## Control Flow
Argument parsing rejects unknown options. The command ensures abi-cafe is cloned, aligns its toolchain file, computes the debug backend path, constructs a `cargo run --release -- ...` command, then executes it in `clones/abi-cafe`.

## Dependencies
It depends on `crate::utils::git_clone`, `run_command_with_output`, Cargo, abi-cafe, and a debug-built backend dylib.

## Integration Points
This command plugs external ABI testing into the local `y` build system.

## Risks
It assumes a Unix-style `.so` backend path and debug build location. It depends on network cloning and abi-cafe behavior. The comment notes future subcommands may expand parsing.

## Test/Build Signals
A successful `./y.sh abi-test` run through abi-cafe is the main signal. Failures can be clone errors, missing backend dylib, toolchain mismatch, or ABI pair failures.
