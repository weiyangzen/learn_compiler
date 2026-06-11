# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.h`
Purpose: declares the filter engine and the event-aware wrapper used by ftrace readers. `FtracePrintFilter::Rule` carries either plain prefix rules or atrace-message rules with split `before_pid_part`/`prefix` matching semantics.

Important symbols/configuration: `FtracePrintFilterConfig::Create` is the bridge from config proto plus translation table into a concrete runtime filter; `IsEventInteresting` is intentionally permissive on parse errors. Dependencies/integration: depends on `ProtoTranslationTable`, `Event`, and generated `FtraceConfig` types. Study note: the header codifies “allow on error” behavior as API contract, which callers must understand when reasoning about dropped versus retained `print` events.
