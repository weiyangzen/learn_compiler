# Research: sources/rust/src/tools/tidy/config/ruff.toml

## Purpose

This file configures Ruff for tidy's Python linting and formatting checks across the Rust repository.

## Important APIs and Data Structures

Important settings are `target-version = "py39"`, `extend-exclude` entries for submodules and vendored projects, `[lint] select = ["B", "E", "EXE", "F"]`, and ignores for `E501`, `F403`, and `F405`.

## Control Flow

Tidy passes this config to Ruff through `--config` in `extra_checks::run_ruff`. Ruff then filters excluded paths, applies selected lint families, and ignores the explicitly accepted rules.

## Dependencies

Dependencies are Ruff's TOML schema and the pinned Ruff version in `requirements.txt`. The exclusion list assumes Rust repository path layout, including CI's possible subdirectory execution.

## Integration Points

It integrates with `--extra-checks=py:lint` and `--extra-checks=py:fmt` by constraining what Python files and lint rules tidy enforces.

## Risks

Risks include stale submodule exclusions, selecting rules unsupported by the pinned Ruff version, or ignoring rules too broadly. Path-prefix hacks must stay aligned with CI checkout layout.

## Test and Build Signals

Signals are successful `ruff check --config src/tools/tidy/config/ruff.toml` and `ruff format` through tidy extra checks.
