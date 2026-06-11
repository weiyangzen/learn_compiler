# Research: sources/perfetto/test/cts/reporter/app/src/android/perfetto/cts/reporter/PerfettoReportService.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/reporter/app/src/android/perfetto/cts/reporter/PerfettoReportService.java`
Purpose: concrete `TraceReportService` implementation that persists incoming trace payloads. Important logic: names output file by `args.getUuid()`, creates it under external files dir, reads all bytes from `args.getFd()`, writes them to disk, throws `IllegalStateException` on failure. Dependencies: Android tracing framework `TraceReportService` and app external storage. Integration role: observable sink used by CTS to confirm report delivery and content. Risk/study note: `readAllBytes()` materializes the whole trace in memory; acceptable for tests but not scalable.
