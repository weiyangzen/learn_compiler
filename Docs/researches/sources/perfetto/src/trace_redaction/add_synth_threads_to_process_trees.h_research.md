# Research: sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.h`
- Purpose: declares the process-tree transform that injects synthetic process/thread records.
- Important symbols: `class AddSythThreadsToProcessTrees : public TransformPrimitive`.
- Dependencies: `trace_redaction_framework.h`, Perfetto status.
- Integration role: pluggable transform primitive for redactor pipelines that rewrite scheduling/thread identity.
- Risks/study notes: visible class-name typo (`Syth`) is part of the public type name, so fixing it later would be source-breaking unless aliased.
