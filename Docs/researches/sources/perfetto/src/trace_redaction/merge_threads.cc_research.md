# Research: sources/perfetto/src/trace_redaction/merge_threads.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/merge_threads.cc`
- Purpose: rewrites non-package thread ids to synthetic per-CPU tids and clears comm where applicable.
- Important symbols: `MergeThreadsPids::Modify`.
- Dependencies: `Context.timeline`, `Context.package_uid`, `Context.synthetic_process`.
- Integration role: modifier used by sched/ftrace redaction to collapse unrelated threads while preserving target-package identities and special pid `0`.
- Risks/study notes: assumes `context.timeline/package_uid/synthetic_process` are valid; pid `0` is intentionally preserved because remapping idle/system threads would break semantics.
