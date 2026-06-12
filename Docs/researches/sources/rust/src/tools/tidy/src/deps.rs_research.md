# Research: sources/rust/src/tools/tidy/src/deps.rs

## Purpose

This module implements tidy's dependency policy checks: allowed licenses, workspace coverage, permitted dependency allowlists, runtime dependency restrictions, proc-macro dependency registration, duplicate dependency checks, and submodule-aware skipping.

## Important APIs and Data Structures

Important data structures include `ListLocation`, `WorkspaceInfo`, `ExceptionList`, `WORKSPACES`, license allowlists, exception lists, permitted dependency lists for rustc/stdlib/Cranelift, and helper functions such as `check`, `check_proc_macro_dep_list`, `check_license_exceptions`, `check_permitted_dependencies`, and `deps_of`.

## Control Flow

`check` starts by validating proc-macro dependency registration, then iterates configured workspaces, skips missing submodules outside CI, requires `Cargo.lock`, runs `cargo metadata --locked --all-features`, verifies workspace roots, checks license exceptions, enforces permitted dependency lists, and applies extra runtime rules to the library workspace.

## Dependencies

Dependencies are `cargo_metadata`, semver parsing, filesystem reads, generated bootstrap `proc_macro_deps`, tidy diagnostics, Cargo with `--locked`, and the Rust repository workspace layout.

## Integration Points

It integrates with `extdeps.rs`, which reuses `WORKSPACES` and submodule handling, and with alphabetical tidy markers in its embedded allowlists. It is one of the central policy gates for dependency changes in Rust.

## Risks

Risks include stale allowlists, false failures when submodules are missing on CI, lockfile drift, and expensive metadata calls over many workspaces. Bless mode rewrites `src/bootstrap/src/utils/proc_macro_deps.rs`, so incorrect metadata can update a policy file incorrectly.

## Test and Build Signals

Signals are `x.py test tidy`, `cargo metadata --locked` success for each workspace, diagnostics for invalid licenses or unpermitted dependencies, and bless regeneration of proc-macro dependency lists when needed.
