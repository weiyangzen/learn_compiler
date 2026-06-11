# Research: sources/perfetto/src/traced/probes/ftrace/compact_sched.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/compact_sched.cc`
Validates sched event ABI assumptions and implements packed “compact sched” bundle serialization for `sched_switch` and `sched_waking`. `ValidateFormatForCompactSched()` inspects runtime event layouts from the translation table, requiring exact field types/sizes/offsets; buffering classes delta-encode timestamps, pack primitive fields, and intern comm strings before `CompactSchedBuffer::WriteAndReset()` writes a `compact_sched` submessage. Risks are strict ABI coupling and bounded interner behavior: if runtime formats drift, compact mode is disabled and higher layers must fall back to verbose event encoding.
