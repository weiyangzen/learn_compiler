# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_metadata.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_metadata.h`
Purpose: per-data-source scratch state while parsing ftrace events, especially PIDs, inode/device pairs, renamed tasks, kernel symbol addresses, and FD tuples. `FtraceMetadata::KernelAddr` uses address-only ordering/equality so `base::FlatSet` behaves like a deduplicating address map, with `index` assigned on first insert to preserve discovery order.

Important symbols/configuration: `AddInode` suppresses self-observation by caching `getpid()` and comparing against `last_seen_common_pid`; `AddPid` uses a `std::bitset<32768>` fast path for hot PID dedupe; `Clear` resets all accumulated metadata plus per-event state. Dependencies/integration: relies on `InodeBlockPair` from traced data source types and Perfetto logging checks, and is meant to be drained by data sources after `OnFtraceDataWrittenIntoDataSourceBuffers`. Risks/study notes: the static cached PID assumes no fork/exec behavior inside the process; the PID bitmap hardcodes an Android-typical PID max and falls back to `FlatSet` outside that range.
