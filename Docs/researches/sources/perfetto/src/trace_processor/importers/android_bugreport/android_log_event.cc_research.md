# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.cc`
- Purpose: provides log-format detection utilities and a cheap file-level heuristic for “is this Android logcat text?”.
- Important symbols/config: `DetectFormat` distinguishes `kPersistentLog` vs `kBugreport` by token layout and priority-column position; `IsAndroidLogcat` scans only the first 4 KiB and skips `--------` marker lines.
- Dependencies/integration: uses `base::SplitString` and `StringView`; called before full parsing to select/import the right reader path.
- Risks/study notes: detection is heuristic, not grammar-complete; converting the line to `std::string` for tokenization is simple but allocates; files with long marker prefixes or malformed first lines may evade detection.
