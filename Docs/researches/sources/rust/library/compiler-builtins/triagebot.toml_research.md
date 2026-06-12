# Research: sources/rust/library/compiler-builtins/triagebot.toml

## Purpose
This configuration enables Rust triagebot behavior for the `compiler-builtins` subtree. It documents and configures repository automation for pull requests and issue hygiene.

## Important APIs/Data Structures
The file is TOML with sections `[no-merges]`, `[issue-links]`, `[transfer]`, and `[range-diff]`. `no-merges.exclude_titles` exempts "Rustc pull update". `issue-links.check-commits = "uncanonicalized"` requests checking commit issue links.

## Control Flow
There is no executable control flow. Triagebot reads the sections and applies the corresponding automation: merge-commit warnings, issue-link canonicalization checks, transfer commands, and range-diff comments after rebases.

## Dependencies
It depends on Rust's triagebot service and the semantics documented in Forge. It is independent of the Rust crate build.

## Integration Points
The file integrates the vendored `compiler-builtins` area with Rust project PR automation. It affects review workflow rather than generated binaries or tests.

## Risks
Misconfiguration can create noisy PR comments, miss merge commits, or fail to catch uncanonicalized issue links. Because this is subtree-local, settings need to stay compatible with upstream Rust automation.

## Test/Build Signals
There are no build signals. Validation is operational: triagebot should accept the TOML and exhibit the configured behavior on relevant pull requests.
