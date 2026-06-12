# Research: sources/rust/src/bootstrap/src/utils/change_tracker/tests.rs

## Purpose
This file provides a minimal regression test for `find_recent_config_change_ids` fallback behavior.

## Important APIs and Data Structures
The test imports `CONFIG_CHANGE_HISTORY` and `find_recent_config_change_ids`. It treats the static history length as the expected full fallback count.

## Control Flow
The test calls `find_recent_config_change_ids(usize::MAX)` and expects no changes because that id is newer than the latest known change. It then calls `find_recent_config_change_ids(0)` and expects the entire history because no known change id is equal to or less than zero.

## Dependencies
The file depends only on the sibling `change_tracker` module through crate re-exports and standard assertions.

## Integration Points
This protects the behavior used when a local configuration records an unknown future id or an invalid/stale id. It indirectly supports user-facing bootstrap configuration diagnostics.

## Risks
Coverage is intentionally small. It does not test exact matches, mid-history slicing, `human_readable_changes`, `ChangeSeverity` display, or whether `CONFIG_CHANGE_HISTORY` is sorted by merge date.

## Test and Build Signals
Passing tests indicate the high and low fallback branches still behave as expected. A failure suggests changed semantics around unknown change ids or an empty/malformed history.
