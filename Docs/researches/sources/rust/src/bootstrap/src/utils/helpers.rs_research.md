# Research: sources/rust/src/bootstrap/src/utils/helpers.rs

## Purpose
`helpers.rs` collects cross-cutting bootstrap utility functions for panic diagnostics, platform-specific filenames and library paths, filesystem operations, target predicates, test filtering, linker flag construction, git command setup, and small formatting helpers.

## Important APIs and Data Structures
The `t!` macro unwraps `Result` values with better panic context using `PanicTracker`. File/platform helpers include `exe`, `split_debuginfo`, `is_dylib`, `is_debug_info`, `libdir`, `symlink_dir`, `move_file`, `mtime`, `up_to_date`, `unhashed_basename`, `dir_is_empty`, and `set_file_times`. Target/build helpers include `get_host_target`, `forcing_clang_based_tests`, `use_host_linker`, `target_supports_cranelift_backend`, `make`, `linker_args`, `linker_flags`, and `add_rustdoc_cargo_linker_args`.

`TestFilterCategory` describes how a path relates to a test suite. `TimeIt` is an RAII timer. `LldThreads` selects whether LLD thread-disabling flags should be emitted. Formatting helpers include `extract_beta_rev`, `hex_encode`, and `check_cfg_arg`. `git` creates a cached `BootstrapCommand` with git-related inherited environment variables removed.

## Control Flow
Most helpers are direct pure or filesystem wrappers. `up_to_date` compares destination mtime with a file or recursively with directory contents. `is_dylib` treats AIX `.a` archives as dynamic libraries only when archive members contain `.so`. Linker flag generation consults bootstrap LLD override mode and, when needed, lazily probes external `lld --version` to choose old or new no-thread flags. `is_valid_test_suite_arg` strips leading `.`, validates path existence under `builder.src`, then returns suite, sub-argument, or uninteresting classification.

## Dependencies
The module depends on `Builder`, `Config`, `TargetSelection`, `BootstrapCommand`, `command`, `BootstrapOverrideLld`, `shared_helpers`, the `object` crate for archive inspection, standard filesystem/environment APIs, and `OnceLock`.

## Integration Points
`lib.rs` imports many helpers for path naming, symlinking, copying timestamps, split debuginfo, mtime checks, git commands, and linker setup. Build steps use test-suite filtering, dynamic library path injection, and command setup. Shim-safe helpers are re-exported from `shared_helpers`.

## Risks
The `t!` macro panics rather than propagating errors. Several helpers use target substring checks that must evolve with target support. `unhashed_basename` assumes a hyphen exists after the `cc` crate hash prefix. `get_clang_cl_resource_dir` asserts that clang can locate compiler-rt builtins. `lld_flag_no_threads` caches one flag pair globally, so mixed external LLD behavior in one invocation is not modeled.

## Test and Build Signals
The companion tests cover make selection, beta revision parsing, hex encoding, check-cfg formatting, symlink creation, file time setting, and submodule path lookup. Runtime build signals include panic context from `t!`, verbose command execution from `git`/linker probing, and generated linker/rustdoc flags.
