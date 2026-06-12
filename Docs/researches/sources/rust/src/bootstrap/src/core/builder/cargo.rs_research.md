# Research: sources/rust/src/bootstrap/src/core/builder/cargo.rs

## Purpose

This file builds the bootstrap-specific Cargo invocation layer. It wraps `BootstrapCommand` in a `Cargo` struct that accumulates Cargo arguments, environment variables, Rust compiler flags, rustdoc flags, host-only rustc wrapper flags, profile choice, target metadata, and stage/mode context before converting the wrapper into the executable command. The module is responsible for making Cargo builds run through bootstrap's rustc/rustdoc shims, with the correct sysroot, linker, target, profile, lints, unstable flags, dependency tracking, remapping, and build-script environment.

It also extends `Builder` with the lower-level `bare_cargo` constructor and the full `cargo` constructor used by `Cargo::new`. The result is the central configuration point for build, check, clippy, doc, test, miri, install, and related Cargo-driven bootstrap work.

## Important APIs/Data Structures

`Rustflags` stores a whitespace-delimited flag string plus the `TargetSelection` used for target-specific environment propagation. Its key methods are `arg`, `env`, `propagate_cargo_env`, and `propagate_rustflag_envs`. It deliberately rejects flags containing spaces because the final representation is a single string.

`HostFlags` stores rustc flags passed only to the rustc shim for host compilations such as build scripts and proc macros. It encodes flags into `RUSTC_HOST_FLAGS` with a space separator.

`Cargo` owns the command under construction and records `compiler`, `mode`, `target`, `rustflags`, `rustdocflags`, `hostflags`, `allow_features`, `build_compiler_stage`, `extra_rustflags`, and optional Cargo profile. Public APIs include `new`, `new_for_mir_opt_tests`, `arg`, `args`, `env`, `append_to_env`, `rustflag`, `rustdocflag`, `allow_features`, `release_build`, `profile`, `compiler`, `mode`, `add_rustc_lib_path`, `current_dir`, and `into_cmd`.

`impl From<Cargo> for BootstrapCommand` is the finalization point. It injects profile args, applies extra flags, propagates `RUSTFLAGS`/`RUSTDOCFLAGS`/`CARGOFLAGS` variants, sets final `RUSTFLAGS`, `RUSTDOCFLAGS`, `RUSTC_HOST_FLAGS`, and `RUSTC_ALLOW_FEATURES`, then returns the underlying `BootstrapCommand`.

`Builder::bare_cargo` configures command selection and basic Cargo execution context. `Builder::cargo` performs the full bootstrap setup. `cargo_profile_var` maps a profile key such as `DEBUG` to the mode-specific Cargo profile environment variable name.

## Control Flow

Callers usually enter through `Cargo::new`, which delegates to `builder.cargo(...)`, adds `-Zjson-target-spec` for synthetic targets, and configures the linker unless the command kind is `Clean`, `Check`, `Format`, or `Setup`. MIR-opt tests use `new_for_mir_opt_tests` to skip linker configuration.

`Builder::bare_cargo` selects the executable path or wrapper command depending on `Kind` (`cargo clippy`, `cargo miri`, or normal Cargo), applies quiet/color behavior, sets the source root as current directory, chooses `CARGO_TARGET_DIR`, forces Cargo build-dir into bootstrap's output tree, passes `--target` for non-install operations, and clears old-style jobserver environment variables.

`Builder::cargo` starts from `bare_cargo`, then layers in bootstrap-specific behavior: dirty checks for codegen backends and rustdoc, profile environment names, dynamic library path capture, `RUST_CHECK`, sysroot selection, bootstrap stage interpretation, rustflags/rustdocflags construction, check-cfg and unstable compiler flags, proc-macro support probing for cross targets, Cargo unstable options, metadata separation, rustc/rustdoc shim environment, Miri sysroot setup, profile optimization/debug settings, debuginfo remapping, `RUSTC_BOOTSTRAP`, test thread setup, snapshot compiler variables, LLVM library path workarounds, incremental settings, lint injection, platform guard flags, required release/build metadata, lock/frozen behavior, dynamic linking policy, target-specific extra rustflags, and default profile selection.

`Cargo::configure_linker` is called after `Builder::cargo` for most command kinds. It adds rpath/linker rustflags, host and target linker variables, linker flags for rustc and rustdoc, gzip debug link args, `-Alinker-messages`, and build-script C/C++ tool environment such as `CC_$TARGET`, `CFLAGS_$TARGET`, `AR_$TARGET`, `RANLIB_$TARGET`, `CXX_$TARGET`, and `CXXFLAGS_$TARGET`.

Conversion through `into_cmd`/`From<Cargo>` must happen last because environment propagation intentionally overrides earlier accumulated flags and appends user-supplied `CARGOFLAGS`.

## Dependencies

This file depends on `Builder` and `Kind` from the surrounding module, `SourceType` for lint/source classification, `SplitDebuginfo` and `Color` from config, build-stamp helpers, linker/check-cfg helper functions, and many root crate types including `BootstrapCommand`, `Compiler`, `Config`, `DryRun`, `GitRepo`, `Mode`, `RemapScheme`, `TargetSelection`, and command constructors.

It calls many `Builder` methods supplied by `mod.rs` and broader bootstrap state, including sysroot/libdir/rustc/rustdoc path helpers, `stage_out`, `native_dir`, `llvm_config`, `std`, `rustc_cmd`, `cargo_miri_cmd`, `cargo_clippy_cmd`, target compiler/toolchain lookups, configuration flags, and helper command execution.

It relies on environment variables as an API boundary: user-supplied `RUSTFLAGS`, target-specific `CARGO_TARGET_*_RUSTFLAGS`, bootstrap-specific `RUSTFLAGS_BOOTSTRAP`/`NOT_BOOTSTRAP`, `RUSTDOCFLAGS*`, `CARGOFLAGS*`, existing `RUSTC_WRAPPER`, `MAKEFLAGS`, target C/C++ variables, and many shim inputs consumed by `src/bootstrap/bin/rustc.rs` and `rustdoc.rs`.

## Integration Points

The main integration point is `Builder::cargo`, which is used by build-step implementations needing a configured Cargo command. The resulting command integrates Cargo with bootstrap's staged compiler model via `RUSTC_WRAPPER`, `RUSTC`, `RUSTC_REAL`, `RUSTC_STAGE`, `RUSTC_SYSROOT`, `RUSTC_LIBDIR`, `RUSTDOC`, `RUSTDOC_REAL`, and related environment.

`Cargo::configure_linker` bridges bootstrap's compiler/linker discovery into Cargo and build scripts. It coordinates host artifacts separately from target artifacts to avoid fingerprint instability and cross-compilation failures.

The profile configuration integrates with Cargo profiles through `CARGO_PROFILE_{DEV,RELEASE,DIST}_*` variables. The code also integrates with rustc source reproducibility via remap-related env vars and with CI/local workflow knobs such as timings, lock/frozen modes, blessing tests, deny warnings, and output verbosity.

`cargo_profile_var` is re-exported from `mod.rs`, so other builder code can compute profile variables using the same profile selection policy.

## Risks

Flag encoding is space-delimited, so any flag or value requiring literal spaces must be represented specially or it will trip assertions or be split incorrectly. The rustdoc crate-version path uses tab replacement as a workaround for this limitation.

Many settings affect Cargo fingerprints. Moving where flags are set, especially between `RUSTFLAGS`, wrapper-only env vars, and Cargo args, can cause broad rebuilds or stale artifacts. The file even marks `configure_linker` as needing coverage against unintended cache invalidation.

Stage handling is subtle. Stage0 local rebuilds, snapshot sysroots, tool modes, Miri, Clippy, and proc-macro cross-compilation each have special cases. Incorrect changes can silently use the wrong sysroot, wrong libdir, or wrong compiler wrapper.

Environment propagation order matters. `From<Cargo>` intentionally applies inherited and bootstrap-specific flags at the end. Reordering can break user overrides or bootstrap's own required cfgs.

Platform-specific linker/rpath and C/C++ build-script setup is high risk. Apple rpath handling, non-Windows `$ORIGIN`, MSVC clang-cl exceptions, ccache wrapping, and `crt-static` host/target differences all encode platform assumptions.

## Test/Build Signals

Direct unit coverage is not present in this file. Expected signals are successful `x.py` build/check/doc/test flows that exercise Cargo setup for different `Kind`, `Mode`, stage, host, and target combinations.

Important regression signals include unexpected Cargo rebuilds, fingerprint invalidations, missing sysroot artifacts, linker failures, rustdoc using the wrong compiler, proc-macro failures during cross builds, build-script C/C++ compiler discovery failures, and different behavior between dry-run and real execution.

The comment near `configure_linker` identifies cache invalidation around linker configuration as a known test gap. CI scenarios with `--locked`, vendoring, `deny-warnings`, stage0/stage1 transitions, target-specific rustflags, and cross compilation are the strongest build signals for this file.
