# Research: sources/rust/rust-bors.toml

## Purpose
This TOML file configures Rust's bors/merge-queue behavior, approval blocking labels, CI timing expectations, and label transitions after approval or build outcomes.

## Important APIs/Data Structures
Top-level keys include `timeout`, `labels_blocking_approval`, `min_ci_time`, `merge_queue_enabled`, and `report_merge_conflicts`. The `[labels]` table defines arrays of label mutations for `approved`, `unapproved`, `try_failed`, `auto_build_succeeded`, and `auto_build_failed`.

## Control Flow
Bors-like automation reads the config, blocks approval when listed labels are present, enforces timing thresholds, runs merge queue logic, and applies label mutations according to event outcomes.

## Dependencies
The file depends on the automation system's TOML schema and on repository label names staying stable. It also assumes CI timing semantics where builds under `min_ci_time` are suspicious.

## Integration Points
It integrates GitHub PR labels, CI status, merge queue operation, and conflict reporting. The label mutations move PRs among waiting-on-author, waiting-on-review, waiting-on-bors, blocked, crater, and merged states.

## Risks
Misnamed labels can silently break workflow automation. Overbroad blocking labels can prevent valid approvals, while missing blocking labels can permit premature merges. Timeout/min-time settings must match CI reality.

## Test/Build Signals
Signals are operational rather than compile-time: bors acceptance of the config, correct PR label transitions, merge queue behavior, and CI failures when runs are too short or exceed the timeout.
