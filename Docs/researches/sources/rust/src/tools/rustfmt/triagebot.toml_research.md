# Research: sources/rust/src/tools/rustfmt/triagebot.toml

## Purpose

This TOML file configures triagebot behavior for the rustfmt repository area, including labels, autolabels, review-state transitions, range-diff comments, review-change links, shortcuts, and PR assignment support.

## Important APIs and Data Structures

Important tables include `[relabel]`, `[autolabel.*]`, `[review-submitted]`, `[review-requested]`, `[range-diff]`, `[review-changes-since]`, `[shortcut]`, and `[assign]`. Data structures are TOML arrays of labels and trigger file prefixes.

## Control Flow

Triagebot consumes the file in response to GitHub events. New issues and PRs can be labeled automatically, merged PRs can receive `release-notes`, CI/meta path changes can map to area labels, and review events move PRs between waiting-on-review and waiting-on-author.

## Dependencies

Dependencies are triagebot's configuration schema and the Rust forge documentation for PR assignment, range-diff, review-change links, and shortcuts. The config assumes the labels it references exist in the repository.

## Integration Points

It integrates with rustfmt GitHub automation rather than the Rust compiler build. It affects contributor workflow, review queues, and metadata attached to rustfmt issues and PRs.

## Risks

Risks include stale labels, overly broad trigger paths, or review-state transitions that fight manual triage. Empty or incomplete assignment configuration may also be surprising if maintainers expect automatic assignment behavior.

## Test and Build Signals

Validation signals are triagebot configuration loading and observed GitHub label behavior on rustfmt issues and PRs. There is no Cargo build signal for this file.
