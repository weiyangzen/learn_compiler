# Research: sources/rust/src/tools/rust-analyzer/xtask/src/release/changelog.rs

## Purpose

Builds an AsciiDoc changelog body from the git history between the previous release tag and HEAD. It groups pull requests into features, fixes, internal improvements, others, or skips.

## Important APIs and Data Structures

The main API is `get_changelog`. Supporting structures are `PrKind`, `PrInfo`, and parsers `parse_pr_number`, `parse_changelog_line`, and `parse_title_line`. The output is a single formatted AsciiDoc string containing `pr:`, `commit:`, and `release:` macros.

## Control Flow

`get_changelog` reads `GITHUB_TOKEN`, walks `git log prev_tag..HEAD --reverse`, extracts PR numbers from merge lines, queries GitHub issue metadata and comments with `curl`, pulls fields with `jq`, prefers the most recent `changelog ...` directive, falls back to title prefixes, then appends categorized bullet lines.

## Dependencies

Depends on `xshell`, `curl`, `jq`, GitHub issue/comment API responses, and environment variable credentials. It uses minimal JSON handling through shell commands to keep Rust dependency weight low.

## Integration Points

Integrated by `release.rs` to create website changelog posts and by the publish converter indirectly through the AsciiDoc macros it emits. The categorization convention depends on contributor comments containing `changelog feature`, `fix`, `internal`, or `skip`.

## Risks

Risks include brittle JSON unescaping, assumptions about quoted `jq` output, skipped PRs when GitHub queries fail, and category drift if PR title conventions change. The code also assumes merge commit formats from GitHub or homu.

## Test and Build Signals

Test signals are parser-focused unit coverage if added, dry-run changelog generation against recent history, and checking that generated categories and PR links render through `publish/notes.rs`.
