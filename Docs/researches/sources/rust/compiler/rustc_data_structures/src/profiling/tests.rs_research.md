# Research: sources/rust/compiler/rustc_data_structures/src/profiling/tests.rs

## Purpose
These tests verify `JsonTimePassesEntry` formatting used by `-Z time-passes` JSON output.

## Important APIs/Data Structures
The file directly constructs `JsonTimePassesEntry` with pass name, duration seconds, and optional RSS start/end values.

## Control Flow
`with_rss` formats an entry with numeric RSS fields. `no_rss` formats an entry with `null` RSS fields.

## Dependencies
The tests import `JsonTimePassesEntry` from the parent module.

## Integration Points
The output strings are consumed by tooling that parses stderr lines emitted by `print_time_passes_entry`.

## Risks
The test checks exact string formatting but does not cover escaping pass names or the surrounding `time: ` prefix emitted by the public print function.

## Test/Build Signals
Expected strings confirm the JSON object shape: `pass`, `time`, `rss_start`, and `rss_end`.
