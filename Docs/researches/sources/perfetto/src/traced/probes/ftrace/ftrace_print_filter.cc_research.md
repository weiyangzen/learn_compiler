# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.cc`
Purpose: implements rule-based filtering for `ftrace/print` payloads, including raw prefix matching and atrace-style `TYPE|pid|prefix...` matching. `PrefixMatches` is length-bounded via the caller’s `size`, while `AtraceMessageMatches` validates separators and a numeric PID segment before checking the trailing prefix.

Important symbols/configuration: `FtracePrintFilter` builds ordered `Rule`s from `FtraceConfig::PrintFilter`; first matching rule wins, default is allow. `FtracePrintFilterConfig::Create` introspects `ProtoTranslationTable` to find `ftrace/print`, confirms the `buf` field exists and uses `kCStringToString`, then caches event id, event size, and `buf` offset for cheap runtime checks. Risks/study notes: parse failures are fail-open (`IsEventInteresting` returns `true` on malformed/truncated events after logging `DFATAL`), which protects trace integrity but weakens filtering guarantees.
