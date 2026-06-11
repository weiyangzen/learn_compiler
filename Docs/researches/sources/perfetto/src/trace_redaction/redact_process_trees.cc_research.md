# Research: sources/perfetto/src/trace_redaction/redact_process_trees.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_process_trees.cc`
- Purpose: filters `TracePacket.process_tree` entries by pid/tid connectivity to the target package, then applies a `ProcessTreeModifier`.
- Key flow: `Transform` requires `package_uid`, `timeline`, and `synthetic_process`; locates `process_tree`, copies all non-tree fields unchanged, and passes packet timestamp plus tree bytes into `OnProcessTree`.
- Important symbols: `ProcessTreeDoNothing` is a no-op modifier; `ProcessTreeCreateSynthThreads` appends one synthetic process named `"Other-Processes"` plus one synthetic thread per remaining synthetic tid, naming them `"cpu-<tid>"`.
- Dependencies/integration: uses `PidFilter`-style inclusion indirectly via `filter_->Includes`; integrates with synthetic-thread generation in the broader pipeline so redacted traces still retain non-target CPU activity attribution.
- Risks/study notes: code assumes `TracePacket.timestamp` has been verified upstream; synthetic thread insertion depends on `Context.synthetic_process` being populated correctly and can duplicate data across repeated process-tree packets if used naïvely.
