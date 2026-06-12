# Research: sources/rust/src/ci/citool/src/jobs.rs

## Purpose

This module parses and validates Rust CI job definitions and computes the GitHub Actions matrix for PR, try, auto, optional, and main workflows.

## Important APIs and Data Structures

Core types are `Job`, `JobEnvironments`, `JobDatabase`, `GithubActionsJob`, and `RunType`. Public APIs are `load_job_db`, `calculate_job_matrix`, and `find_linux_job`. Important helpers include `register_pr_jobs_as_auto_jobs`, `validate_job_database`, `substitute_github_vars`, `skip_jobs`, and pattern-based auto/optional job lookup.

## Control Flow

Loading applies YAML merge keys, deserializes the database, auto-registers PR jobs into auto jobs when absent, and validates duplicate names, PR/auto equivalence carve-outs, and auto fail-fast policy. Matrix calculation selects jobs/envs by run type, expands custom try-job glob patterns, enforces a custom job count limit, substitutes GitHub run variables in runner names, filters by channel, merges base/job env maps, injects `DIST_TRY_BUILD` for default try jobs, serializes JSON, and prints `run_type`.

## Dependencies

It depends on `serde_yaml`, `serde_json`, `glob_match`, `anyhow`, `GitHubContext`, environment variables `GITHUB_RUN_ID`/`GITHUB_RUN_ATTEMPT`, and the jobs YAML schema.

## Integration Points

This is the policy layer behind GitHub Actions job scheduling and local job lookup. Tests and CI workflows rely on its output format (`jobs=...`, `run_type=...`) to feed matrix steps.

## Risks

Validation policy is intentionally strict: PR jobs must not become PR-only red blockers, auto jobs should fail fast unless explicitly optional, and custom try patterns must not expand too broadly. YAML merge handling is limited to repeated `apply_merge` depth. Output format changes can break workflow consumers.

## Test and Build Signals

Signals are passing unit and integration tests, stable insta snapshots for matrix outputs, duplicate/divergence policy panics where expected, successful channel filtering, and correct custom try-job expansion including optional jobs.
