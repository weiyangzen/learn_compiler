# Research: sources/rustfmt/triagebot.toml

## Purpose

This file configures Rust project triagebot behavior for the rustfmt repository, including label permissions, automatic labels, review-state transitions, range-diff links, shortcuts, and assignment support.

## Important APIs and Data Structures

Important tables include `[relabel]`, multiple `[autolabel.*]` tables, `[review-submitted]`, `[review-requested]`, `[range-diff]`, `[review-changes-since]`, `[shortcut]`, and `[assign]`. Lists define allowed unauthenticated label globs, trigger labels, excluded labels, and trigger files.

## Control Flow

Triagebot consumes the TOML configuration on GitHub issue/PR events. New issues receive `needs-triage`, merged PRs receive `release-notes`, regression labels can trigger `I-prioritize`, file paths trigger area labels, and review events move PRs between waiting-on-review and waiting-on-author states.

## Dependencies

It depends on triagebot's documented TOML schema and Rust project label conventions such as `C-*`, `S-*`, `A-CI`, and `A-meta`.

## Integration Points

The file integrates with GitHub issue and PR automation for rustfmt and with project contributor workflows around reviews, relabeling, and release notes.

## Risks

Risks include label churn from overly broad file triggers, stale label names, unauthenticated relabel permissions being too permissive, and unexpected review-state flips.

## Test and Build Signals

Signals are triagebot behavior on new issues/PRs, TOML parse validity, and expected labels appearing or disappearing after review and file-change events.
