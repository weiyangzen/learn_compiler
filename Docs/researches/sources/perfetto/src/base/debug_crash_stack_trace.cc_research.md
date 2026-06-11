# Research: sources/perfetto/src/base/debug_crash_stack_trace.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/debug_crash_stack_trace.cc`
- Purpose: debug-only standalone crash handler that prints a stack trace on fatal signals.
- Important symbols/config: compile-time guards reject release and non-standalone builds; installs handlers for `SIGSEGV`, `SIGILL`, `SIGTRAP`, `SIGABRT`, `SIGBUS`, `SIGFPE`; uses `_Unwind_Backtrace`, optional `libbacktrace`, `dladdr`, and `__cxa_demangle`.
- Dependencies/integration/risks/study notes: integration target is diagnostic tooling, not production safety. The handler performs substantial work that is not generally async-signal-safe, so the file is intentionally constrained to debug standalone builds.
