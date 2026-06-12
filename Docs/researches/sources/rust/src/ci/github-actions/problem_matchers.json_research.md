# Research: sources/rust/src/ci/github-actions/problem_matchers.json

## Purpose
This JSON file defines GitHub Actions problem matchers for Rust CI logs, allowing tidy, Cargo, compiler panic, and rustfmt errors to be annotated in the UI.

## Important APIs/Data Structures
The root key is `problemMatcher`, an array of matcher objects. Owners include `tidy-error-file-line`, `cargo-common`, `compiler-panic`, and `cargo-fmt`, each with regex capture groups mapped to file, line, column, severity, code, or message.

## Control Flow
GitHub Actions loads this file when `run-build-from-ci.sh` emits `::add-matcher::src/ci/github-actions/problem_matchers.json`. Matching is then performed by the Actions runner against subsequent log lines.

## Dependencies
It depends on GitHub Actions problem matcher schema and stable output formats from tidy, Cargo/rustc, ICE reporting, and rustfmt.

## Integration Points
This integrates CI script output with GitHub PR annotations, improving failure navigation without changing the build commands.

## Risks
Regex drift can cause missed or incorrect annotations. Multi-line matchers require specific ordering of diagnostic lines.

## Test/Build Signals
Signals are GitHub Actions annotations appearing for tidy errors, cargo diagnostics, compiler panics, and rustfmt diffs during failing jobs.
