# Research: sources/rust/src/tools/run-make-support/src/env.rs

## Purpose
This module provides panic-on-failure environment and current-directory helpers for run-make tests, plus predicates for compiletest-provided build settings.

## Important APIs/Data Structures
Public APIs include `env_var`, `env_var_os`, `rustc_debug_assertions_enabled`, `std_debug_assertions_enabled`, `std_remap_debuginfo_enabled`, `set_current_dir`, and `jobs`.

## Control Flow
The environment getters read variables and panic with contextual messages if missing or invalid. Debug/remap predicates check for sentinel environment variables. `jobs` reads `__BOOTSTRAP_JOBS`, requires valid UTF-8 and `u32`, and returns the configured parallelism.

## Dependencies
It uses std environment/path APIs and `OsString`.

## Integration Points
Most run-make-support modules call `env_var` to obtain compiler/tool paths and target settings. Compiletest is expected to set variables such as `TARGET`, `RUSTC`, `SOURCE_ROOT`, and bootstrap sentinels.

## Risks
The helpers intentionally panic rather than return `Result`, which is appropriate for tests but unsuitable for long-running tools. `set_current_dir` uses `expect(format!(...))`, allocating the panic message eagerly.

## Test/Build Signals
No direct tests. Missing compiletest environment variables surface as clear panics during run-make test execution.
