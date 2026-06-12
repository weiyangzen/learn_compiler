# Research: sources/rust-clippy/triagebot.toml

## Purpose
Configuration for rust-lang triagebot automation on the rust-clippy repository.

## Important APIs/Data Structures
Defines tables for relabel, shortcuts, merge conflicts, notes, close, transfer, issue links, mentions, no-merge policy, review label transitions, autolabels, concerns, range diff, Zulip notifications, and assignment owners.

## Control Flow
The bot reacts to GitHub events: labels can be applied unauthenticated for allowed prefixes, review requests move waiting labels, lint nominations notify Zulip, and assignment ownership uses path rules.

## Dependencies
Depends on triagebot service semantics, GitHub labels, Zulip stream/topic configuration, and Rust project contributor accounts.

## Integration Points
Connects GitHub issue/PR workflow with Rust project review queues, FCP nomination, no-merge enforcement, and owner assignment.

## Risks
Mistyped labels or usernames can stall workflow automation; overly broad path owners can route reviews incorrectly.

## Test/Build Signals
Operational signals are bot actions on PRs/issues rather than local tests; TOML syntax must remain valid.
