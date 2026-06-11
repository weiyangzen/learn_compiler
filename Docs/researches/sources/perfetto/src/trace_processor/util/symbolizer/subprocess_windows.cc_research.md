# Research: sources/perfetto/src/trace_processor/util/symbolizer/subprocess_windows.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess_windows.cc`
Purpose: Windows implementation of `Subprocess`.

Important symbols/configuration: concatenates command line into a single string, creates inheritable stdin/stdout pipes, launches with `CreateProcessA`, closes child process/thread handles, and implements `WriteFile`/`ReadFile` wrappers.

Dependencies/integration: Windows-only backing for local symbolizer subprocess communication.

Risks/study notes: command-line construction is naive and does not quote/escape arguments robustly. Destructor closes pipe handles but does not explicitly terminate or wait for the child process.
