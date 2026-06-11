# Research: sources/perfetto/src/trace_redaction/scrub_process_stats.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/scrub_process_stats.cc`
- Purpose: filters `TracePacket.process_stats.processes` down to pids included by a configured `PidFilter`.
- Key flow: early-exits without reserialization if no `process_stats` field exists; otherwise requires `package_uid` and `timeline`, reads packet timestamp, copies all non-process entries unchanged, and appends only accepted `ProcessStats::Process` messages.
- Dependencies/integration: relies on upstream verification for the presence of packet timestamp when `process_stats` exists; used in `TraceRedactor` with `ConnectedToPackage`.
- Risks/study notes: `OnProcess` uses `PERFETTO_DCHECK` rather than status error for missing pid, so malformed packets depend on debug builds or prior integrity checks to surface cleanly.
