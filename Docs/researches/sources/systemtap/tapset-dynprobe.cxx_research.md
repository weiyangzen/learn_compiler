# Research: sources/systemtap/tapset-dynprobe.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-dynprobe.cxx`
- Purpose: central synthetic group that merges dyninst-related user-space probe registrations into one emitted `stapdu_target[]` / `stapdu_probe[]` definition set.
- Important symbols/config:
  - `dynprobe_info` carries `has_path`, `offset`, `semaphore_addr`, `flags_string`, `probe_init`.
  - `dynprobe_derived_probe_group` stores entries by executable path and by pid-like key (`info_by_pid`).
  - `emit_info()` encodes either a true uprobe offset or, for pid-based probes, overloads `.offset` with the pid and leaves target path empty.
- Dependencies:
  - Session/translator codegen infrastructure plus `dyninst/uprobes.h` and emitted inclusion of `dyninst/uprobes.c`.
  - Helper API exposed to other tapsets: `enable_dynprobes`, `dynprobe_add_uprobe`, `dynprobe_add_utrace_path`, `dynprobe_add_utrace_pid`.
- Integration role:
  - Avoids each dyninst-capable tapset emitting its own duplicated `stapdu_*` tables.
  - Acts as a collection sink for tapsets such as utrace and likely other user-space probe generators.
- Risks:
  - Path probes and pid probes share one serialized ABI with different field interpretations; downstream consumers must honor that convention exactly.
  - Allocated `dynprobe_info` objects are heap-owned for session lifetime with no visible cleanup here.
- Study notes:
  - This is pure code-generation plumbing. Follow callers of `dynprobe_add_*` to understand actual semantic probe types.
