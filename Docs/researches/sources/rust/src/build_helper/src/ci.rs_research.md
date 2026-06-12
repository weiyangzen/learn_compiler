# Research: sources/rust/src/build_helper/src/ci.rs

## Purpose

This module detects whether helper code is running in CI and provides GitHub Actions log grouping helpers.

## Important APIs and Data Structures

`CiEnv` has `None` and `GitHubActions` variants with `current`, `is_ci`, `is_running_in_ci`, and `is_rust_lang_managed_ci_job`. The nested `gha` module exposes `group` returning a `Group` guard; internals maintain an `ACTIVE_GROUPS` mutex and emit `::group::`/`::endgroup::` markers under GitHub Actions.

## Control Flow

CI detection reads environment variables such as `GITHUB_ACTIONS`, `CI_JOB_NAME`, and `TOOLSTATE_REPO`. Group creation closes any active group before starting a new one, pushes the group name, and the guard's `Drop` ends it and restarts the parent with a continued label if needed.

## Dependencies

It depends on process environment variables, stdout log commands recognized by GitHub Actions, and `std::sync::Mutex` for group stack state.

## Integration Points

Bootstrap and helper commands use `CiEnv` to alter git freshness behavior, diagnostics, and CI-only logic. The grouping guard integrates with CI logs to hide verbose command output while preserving local readability.

## Risks

GitHub Actions does not support nested groups, so the manual close/reopen stack must remain balanced. Environment-variable detection can misclassify local reproductions that set CI variables. Panics while a group is active rely on `Drop` unwinding to restore logs.

## Test and Build Signals

Signals are correct detection in local and GitHub Actions environments, properly balanced log group markers, and tests or CI logs showing subgroup output folded as intended.
