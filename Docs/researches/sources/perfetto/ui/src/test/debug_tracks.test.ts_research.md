# Research: sources/perfetto/ui/src/test/debug_tracks.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/debug_tracks.test.ts`
- Purpose: serial tests for creating, interacting with, pivoting, and removing debug tracks from a SQL query result.
- Important flows: switch omnibox to SQL mode with `:`, run `SQL_QUERY`, click `Add debug track`, name the track, optionally set a pivot column, click a debug slice, close the track.
- Integration role: E2E coverage of SQL-query-to-track workflow and debug-track UI affordances.
- Risk/study note: uses fixed mouse coordinates and DOM text labels; likely brittle across UI layout changes.
