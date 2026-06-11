# Research: sources/perfetto/src/traced/probes/ftrace/cpu_reader.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader.cc`
Implements the hot-path raw ftrace reader/parser: nonblocking page reads per CPU, batch parsing, per-data-source serialization, parse-error reporting, compact sched fast paths, generic-event descriptor emission, and optional kernel symbol interning. Core flow is `ReadCycle() -> ReadAndProcessBatch() -> ProcessPagesForDataSource() -> ParsePagePayload() -> ParseEvent()/ParseField()`, with explicit handling for ring-buffer special record types, `__data_loc`, syscalls, kprobes, printk string pointers, inode/dev-id harvesting into `FtraceMetadata`, and compact sched buffering. Major risks are kernel ABI dependence and error tolerance complexity: parsing continues after page-level failures, some assumptions are architecture-conditional, and partial reads/zero lengths/format mismatches are surfaced as `FtraceParseStatus` rather than fatal termination.
