# Research: sources/rust/src/bootstrap/src/utils/change_tracker.rs

## Purpose
`change_tracker.rs` records significant bootstrap configuration changes and provides helpers to tell users which changes occurred after their recorded change id.

## Important APIs and Data Structures
`ChangeInfo` stores a PR/change id, `ChangeSeverity`, and static summary text. `ChangeSeverity` has `Info` and `Warning` variants and implements `Display` as uppercase labels. `CONFIG_CHANGE_HISTORY` is an ordered static slice of `ChangeInfo` values. `find_recent_config_change_ids` returns the tail of that slice after a known id or a fallback slice for unknown ids. `human_readable_changes` formats a list with severity, summary, and PR links.

## Control Flow
`find_recent_config_change_ids` first searches for an exact current id. If found, it returns all entries after that index. If not found, it compares the supplied id against the maximum known change id: ids newer than the most recent known change return an empty slice, while older or invalid ids return the full history. Formatting is a simple loop that appends one severity line and one PR URL line per change.

## Dependencies
The module depends only on standard formatting traits and its own static data. Its entries reference upstream PR ids and configuration option names but require no runtime I/O.

## Integration Points
`lib.rs` publicly re-exports `CONFIG_CHANGE_HISTORY`, `find_recent_config_change_ids`, and `human_readable_changes`, making them available to configuration loading or diagnostics that need to warn about stale bootstrap configs.

## Risks
Correctness depends on appending new entries in merge-date order as the comments require. The fallback behavior assumes an unknown id lower than the latest is accidental and should show every entry, which can be noisy. The static table can become stale if major bootstrap changes are not recorded or if summaries no longer match current option names.

## Test and Build Signals
The companion tests cover the two broad fallback cases: an id greater than all known entries returns empty, and id `0` returns the whole history. There are no tests for exact-id slicing, formatting, severity display, or table ordering.
