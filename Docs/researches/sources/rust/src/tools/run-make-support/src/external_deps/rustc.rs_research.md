# Research: sources/rust/src/tools/run-make-support/src/external_deps/rustc.rs

## Purpose
This module wraps rustc invocations for run-make tests with target defaults, library paths, and typed methods for common compiler flags.

## Important APIs/Data Structures
Public constructors are `rustc`, `bare_rustc`, and `rustc_minicore`. `Rustc` embeds `Command` and stores an optional target appended just before execution by `impl_common_helpers!`. `rustc_path` and `sysroot` expose configured compiler path and queried sysroot.

## Control Flow
`rustc()` configures host compiler dylib path, adds `-L cwd()`, optionally disables static CRT on musl hosts, and defaults `--target` to `TARGET`. `bare_rustc()` skips default flags/target. Builder methods append many rustc flags for cfg, optimization, metadata, emit, externs, remapping, outputs, LTO, panic strategy, profiles, target, crate type, sysroot, edition, linker args, debuginfo, C++ runtime flags, and unstable options.

## Dependencies
It depends on `Command`, env/path helpers, target predicates, `set_host_compiler_dylib_path`, `source_root`, and std path/string APIs.

## Integration Points
This is the central compiler wrapper for run-make tests. `rustc_minicore` integrates with `tests/auxiliary/minicore.rs` for no-std/minimal-core scenarios.

## Risks
The default target is appended at execution time to allow override; macro behavior is therefore critical. Many methods are thin string formatters and do not validate option values. C++ runtime flags are platform-specific and may become stale.

## Test/Build Signals
Successful downstream rustc invocations and `sysroot()` queries validate behavior. Failures are command panics with captured rustc stderr/stdout.
