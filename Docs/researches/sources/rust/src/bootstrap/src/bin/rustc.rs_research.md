# Research: sources/rust/src/bootstrap/src/bin/rustc.rs

## Purpose
This binary is the rustc shim that Cargo invokes during bootstrap. It selects the correct underlying compiler, injects bootstrap-specific flags, configures sysroots and library paths, supports diagnostics/timing, and preserves the real rustc exit status.

## Important APIs/Data Structures
The main API is `main()`. Helper modules are included from `../utils/shared_helpers.rs` and `../utils/proc_macro_deps.rs`. Important helpers include `dylib_path`, `dylib_path_var`, `exe`, `maybe_dump`, `parse_rustc_stage`, `parse_rustc_verbose`, and `parse_value_from_args`.

## Control Flow
The shim copies Cargo arguments, detects build scripts by absence of `--target` and `-vV`, chooses snapshot or real rustc, handles clippy-driver specially, strips dynamic-link preference for `rustc_driver` when configured, applies wrappers, adds timing/backtrace/lint/tls/sysroot/remap/sysroot-path/unstable/allow-feature flags, optionally dumps command lines, runs the compiler, prints timing/resource usage, invokes an on-fail command, and exits with the compiler's status.

## Dependencies
It depends heavily on environment variables: `RUSTC_SNAPSHOT`, `RUSTC_REAL`, `RUSTC_SYSROOT`, `RUSTC_LIBDIR`, `RUSTC_SNAPSHOT_LIBDIR`, `CFG_COMPILER_BUILD_TRIPLE`, `RUSTC_WRAPPER_REAL`, `RUSTC_*` tuning variables, `MAGIC_EXTRA_RUSTFLAGS`, and dump/timing controls. Unix resource usage uses `libc`; Windows resource usage uses the `windows` crate APIs.

## Integration Points
Cargo uses this shim as `RUSTC` or `RUSTC_WRAPPER` during staged builds. It connects stage0, stageN compiler artifacts, proc-macro/build-script compilation, rustc-private tool builds, clippy checks, and bootstrap command-dump diagnostics.

## Risks
Build-script detection is acknowledged as approximate. Argument rewriting can accidentally drop or duplicate flags. Environment-variable contracts are strict and many missing variables panic. TLS model and additional sysroot handling can break proc macros or rustc_private tools if crate classification is wrong.

## Test/Build Signals
Signals include successful Cargo builds through bootstrap, correct build script compilation with snapshot rustc, clippy integration, `RUSTC_PRINT_STEP_TIMINGS` output, resource usage output on Unix/Windows, and command dumps when requested. Failures often show as wrong sysroot, missing dylibs, or unexpected rustc feature flags.
