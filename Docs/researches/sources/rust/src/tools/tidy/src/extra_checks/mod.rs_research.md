# Research: sources/rust/src/tools/tidy/src/extra_checks/mod.rs

## Purpose

This module coordinates optional tidy checks for non-Rust tooling: Python lint/format, shell lint, C++ formatting, spellcheck, and rustdoc JavaScript lint/typecheck. It also manages Python virtualenv setup, external tool installation, argument parsing, and auto/if-installed filtering.

## Important APIs and Data Structures

Important APIs and data structures include `check`, `ExtraCheckArg`, `ExtraCheckLang`, `ExtraCheckKind`, `ExtraCheckParseError`, `Error`, tool constants for Python, Ruff, pip requirements, spellcheck directories/version, and helpers such as `py_prepare`, `run_ruff`, `get_or_create_venv`, `find_with_extension`, and `ensure_version_or_cargo_install`.

## Control Flow

`check` parses requested extra checks, filters them by installed tools and modified files when requested, partitions config/file passthrough args, prepares Python or Node environments as needed, and runs selected checks. Individual check functions build command arguments, optionally apply bless fixes, print diffs when configured, and report errors through tidy diagnostics.

## Dependencies

Dependencies include Python and pip, the generated requirements file, Ruff and clang-format, shellcheck, Cargo-installed `typos`, npm/node tooling via `rustdoc_js`, git for tracked-file discovery, `similar` for C++ diffs, and tidy diagnostics.

## Integration Points

It integrates the `--extra-checks` CLI option with external formatters and linters. It uses the shared bless and CI flags to decide whether to modify files, print diffs, or install tools with lower optimization on CI.

## Risks

Risks include environmental fragility, network/toolchain availability for installs, stale pinned versions, private parser types used by tests, and partial early returns when shared preparation fails. `if-installed` behavior can silently skip checks, which is intentional but easy to misinterpret.

## Test and Build Signals

Signals are tidy check IDs such as `extra_checks:python_lint`, successful venv creation, command exit statuses, parser unit tests in `extra_checks/tests.rs`, and external tool diagnostics.
