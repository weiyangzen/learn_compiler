# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_bugreport_reader.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_bugreport_reader.cc`
- Purpose: parser/orchestrator for Android `bugreport.zip` archives, combining bugreport text parsing with persistent logcat extraction.
- Important symbols: helper predicates `IsBugReportFile`, `IsLogFile`, `ExtractYearFromBugReportFilename`, `FindBugReportFile`; methods `Parse`, `ParseDumpstateTxt`, `ParsePersistentLogcat`.
- Dependencies: ZIP reader/files, dumpstate and log readers, trace-file tracker, clock tracker, and status helpers.
- Integration role: container-level importer that identifies the main bugreport text file, extracts its year for logcat timestamp reconstruction, parses dumpstate text first, then replays persistent logcat files in timestamp order with deduplication.
- Risks: year extraction is filename-based and comment admits new-year-crossing bugreports will be wrong. `LogFile::operator<` only compares timestamps, so equal-timestamp files are equivalent in the `std::set` ordering and one could be dropped if timestamps collide.
- Study notes: constructor forces global clock to REALTIME for bugreport parsing. Non-log zip entries still get file IDs and compressed sizes recorded even if not parsed.
