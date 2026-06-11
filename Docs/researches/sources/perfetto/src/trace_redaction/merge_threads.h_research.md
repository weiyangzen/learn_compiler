# Research: sources/perfetto/src/trace_redaction/merge_threads.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/merge_threads.h`
- Purpose: declares the pid-remapping modifier for non-package threads.
- Important symbols: `class MergeThreadsPids : public PidCommModifier`.
- Dependencies: `redact_sched_events.h`, `trace_redaction_framework.h`.
- Integration role: plug-in modifier for transforms that rewrite pid/comm fields.
- Risks/study notes: comment says “synthetic pid” though implementation chooses synthetic tids based on CPU.
