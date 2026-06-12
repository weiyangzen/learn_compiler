# Research: sources/rust/src/tools/rust-analyzer/triagebot.toml

## Purpose
This file configures repository automation for Rust triagebot behavior on issues and pull requests.

## Important APIs/Data Structures
Sections configure assignment, shortcuts, relabeling, automatic `S-waiting-on-review`, merge-commit labeling, transfer behavior, and issue-link canonicalization.

## Control Flow
Triagebot reads the TOML sections and applies actions to GitHub events. For example, new PRs get `S-waiting-on-review`, merge commits can trigger labels, and issue links are checked for uncanonicalized commit references.

## Dependencies
The file depends on triagebot's supported configuration schema.

## Integration Points
It affects project workflow rather than Rust compilation. The issue-link rule is tailored to upstreaming this subtree safely.

## Risks
Incorrect labels or title exclusions can cause noisy or missing automation. Since this is not compiler code, syntax validity and bot compatibility are the main concerns.

## Test/Build Signals
There are no local build signals. Validation comes from triagebot accepting the file and expected GitHub automation behavior.
