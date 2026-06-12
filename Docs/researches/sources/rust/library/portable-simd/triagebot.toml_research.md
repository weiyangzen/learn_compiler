# Research: sources/rust/library/portable-simd/triagebot.toml

## Purpose
Configures Rust project triagebot behavior for the portable-simd subtree/project.

## Important APIs/Data Structures
Enables unauthenticated relabeling for selected label prefixes, assignment with non-default-branch warnings, no-merge warnings excluding titles `Sync from`, uncanonicalized issue-link checks in commits, issue transfer, range-diff comments, and review-changes-since links.

## Control Flow
Triagebot reads the TOML configuration in repository automation contexts and applies these policies to issues, PRs, comments, commits, and reviews.

## Dependencies
Depends on triagebot infrastructure and the documented feature names/keys remaining supported.

## Integration Points
Affects repository workflow around portable-simd synchronization PRs, labels, assignments, and review ergonomics; it does not affect Rust build outputs.

## Risks
Automation policy drift can change contributor permissions or warnings. The no-merge exclusion for `Sync from` is tied to subtree synchronization naming conventions.

## Test/Build Signals
Signals appear in GitHub bot behavior rather than local tests: accepted label commands, warnings, range-diff comments, and issue-link checks. TOML syntax errors would surface in bot configuration loading.
