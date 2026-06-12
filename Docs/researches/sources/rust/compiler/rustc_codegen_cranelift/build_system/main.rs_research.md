# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/main.rs

## Purpose

`main.rs` is the entry point for the cg_clif build system binary. It parses commands and flags, establishes compiler/path context, builds or selects a backend, and dispatches to preparation, build, test, ABI Cafe, benchmark, or task-marker checks.

## Important APIs/Data Structures

Important items are `usage`, `arg_error!`, enums `Command`, `SysrootKind`, and `CodegenBackend`, plus the `main` function. It constructs `Compiler` and `Dirs` values and handles flags such as `--out-dir`, `--download-dir`, `--sysroot`, `--no-unstable-features`, `--panic-unwind-support`, `--frozen`, `--skip-test`, and `--use-backend`.

## Control Flow

`main` sets default environment knobs, parses the command and flags, handles `prepare` and `check-todo` early, determines rustup or explicit compiler paths, derives host and target triples, prepares build/dist directories, poisons implicit `CARGO_TARGET_DIR`, `RUSTC`, and `RUSTDOC` to force explicit configuration, builds or selects the backend, then dispatches to `tests`, `abi_cafe`, `build_sysroot`, or `bench`.

## Dependencies

Dependencies are all sibling modules, rustup when explicit tool paths are absent, environment variables `CARGO`, `RUSTC`, `RUSTDOC`, `HOST_TRIPLE`, `TARGET_TRIPLE`, filesystem paths, and process exit behavior.

## Integration Points

It integrates every other build-system component and is the implementation behind documented `./y.sh` commands. Its `CodegenBackend` and `SysrootKind` enums are shared with sysroot, tests, and ABI Cafe code.

## Risks

Risks include manual argument parsing, reliance on current working directory, process-wide environment mutation, and strict assumptions about compiler variable combinations. Cross-compilation and builtin-backend mode have narrower valid paths.

## Test/Build Signals

Signals are correct usage output, early failure on invalid flags, successful command dispatch for each documented subcommand, and no accidental use of implicit Cargo target or compiler settings.
