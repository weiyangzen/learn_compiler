# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/abi_cafe.rs

## Purpose

`abi_cafe.rs` wires cg_clif into the external ABI Cafe test suite to compare Rust, C, and cg_clif calling-convention behavior.

## Important APIs/Data Structures

Important structures are the pinned `ABI_CAFE_REPO` `GitRepo`, the `ABI_CAFE` `CargoProject`, and `run(sysroot_kind, dirs, cg_clif_dylib, rustup_toolchain_name, bootstrap_host_compiler, panic_unwind_support)`. It also uses `CodegenBackend` and `SysrootKind` from `main.rs`.

## Control Flow

`run` creates the download directory, fetches and patches ABI Cafe, builds a sysroot for the host triple, chooses supported pair combinations based on platform, constructs an `abi-cafe` cargo run command, adds rules, conventions, pair arguments, and the cg_clif backend path or builtin name, then runs it in the ABI Cafe source directory.

## Dependencies

Dependencies include `GitRepo`, `CargoProject`, `build_sysroot::build_sysroot`, wrapper compiler paths, `scripts/abi-cafe-rules.toml`, host platform cfgs, and process execution through `spawn_and_wait`.

## Integration Points

The module is reached from the `abi-cafe` command in `main.rs`; it consumes backend output from `build_backend.rs` or `--use-backend`, and it validates ABI behavior beyond the local example suite.

## Risks

Risks are external repository checksum drift, unsupported cross-compilation, platform-specific pair restrictions, and false failures when ABI Cafe gains cases not supported by cg_clif. The command intentionally limits conventions to `c` and `rust` because others are not ready.

## Test/Build Signals

Build/test signals are `./y.sh abi-cafe`, successful repository fetch and patch, sysroot build completion, and ABI Cafe run completion using the configured rules file.
