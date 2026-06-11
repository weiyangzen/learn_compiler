# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.cc`
- Purpose: parses logcat text lines into `AndroidLogEvent`s, handles year inference, optional timezone deferral, buffering, and duplicate suppression variants.
- Important symbols/config: `ReadNumAndAdvance` is the token parser for both integer and scaled-decimal fields; `GuessYear` uses sorter max timestamp + clock conversion; `ProcessEvent` optionally buffers until `clock_tracker->timezone_offset()` is known.
- Dependencies/integration: emits via `TraceSorter::Stream<AndroidLogEvent>` to `AndroidLogEventParser`; uses `clock_tracker`, `clock_converter`, `stats_tracker`, and proto Android log priority enums.
- Risks/study notes: format detection is locked on the first valid line and mixed-format streams still reuse that decision; MM-DD lines rely on guessed/default year, so cross-year logs can skew; buffered pre-TZ events are stored at millisecond resolution, matching dumpstate but losing sub-ms distinctions for that deferred path.
