# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.h`
- Purpose: declares the core reader plus `BufferingAndroidLogReader` and `DedupingAndroidLogReader`.
- Important symbols: `TimestampedAndroidLogEvent` is the dedupe key `(ms timestamp, event, matched)`; base class exposes overridable `ProcessEvent`, `SendToSorter`, and `FlushNonTzAdjustedEvents`.
- Integration role: supports a two-phase import pattern where persistent logcat is buffered first and dumpstate log sections are filtered against it later.
- Risks/study notes: dedupe is intentionally one-shot via `matched`; repeated duplicate events at the same timestamp are not all suppressed unless buffered input contained corresponding multiplicity.
