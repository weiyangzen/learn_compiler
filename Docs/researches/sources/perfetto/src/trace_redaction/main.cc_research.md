# Research: sources/perfetto/src/trace_redaction/main.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/main.cc`
- Purpose: CLI entrypoint for running trace redaction on an input trace for a target package.
- Important symbols: internal `Main(input, output, package_name)`, process-priority lowering on Android builds, `main(argc, argv)`.
- Dependencies: `TraceRedactor::CreateInstance`, `Context`, build flags, logging.
- Integration role: packaging boundary between redaction library and executable tool.
- Risks/study notes: accepts exactly three arguments after program name; Android-only `setpriority` return value is ignored; `verify_integrity.h` is included but not used in this file.
