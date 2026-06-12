# Research: sources/rust/src/ci/citool/src/jobs/tests.rs

## Purpose

This file contains citool job database unit tests for pattern lookup, production job validation, PR-to-auto invariants, duplicate detection, allowed/forbidden PR-auto divergence, and auto fail-fast policy.

## Important APIs and Data Structures

Important helpers are `check_pattern` and `validate_codebuild_image`. Tests cover `lookup_job_pattern`, `validate_jobs`, `pr_job_implies_auto_job`, `implied_auto_job_keeps_env_and_fails_fast`, `duplicate_job_name`, `auto_job_can_override_pr_job_spec`, `compatible_divergence_pr_auto_job`, `incompatible_divergence_pr_auto_job`, and `auto_job_continue_on_error`.

## Control Flow

Most tests build inline YAML job databases and call `load_job_db`, then inspect resulting job lists or expect panics. `validate_jobs` loads the real `JOBS_YML_PATH`, traverses all jobs, and ensures CodeBuild Dockerfiles exist and use `ghcr.io` in every `FROM` line.

## Dependencies

It depends on `serde_yaml`, filesystem access to Dockerfiles, `DOCKER_DIRECTORY`, `JOBS_YML_PATH`, `utils::read_to_string`, and the job validation logic in `jobs.rs`.

## Integration Points

These tests enforce CI scheduling policy and Docker image registry requirements. They directly protect changes to `src/ci/github-actions/jobs.yml` and Dockerfiles.

## Risks

The real-jobs validation can fail when Dockerfile paths move or CodeBuild policy changes. Inline YAML fixtures must stay aligned with required schema fields. Panic-message assertions are coupled to error text.

## Test and Build Signals

Signals are passing citool unit tests, no CodeBuild Docker Hub base images, expected panics for invalid databases, and correct glob matches for auto/optional jobs.
