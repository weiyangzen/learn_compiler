# Research: sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.cc`
- Purpose: mutates `TracePacket.process_tree` to append one synthetic process and per-CPU synthetic threads.
- Important symbols: local `AddProcessToProcessTree`, `AddThreadsToProcessTree`, `AddSythThreadsToProcessTrees::Transform`.
- Dependencies: `proto_util`, `TransformPrimitive`, `SyntheticProcess` from framework context, `TracePacket`/`ProcessTree` pbzero messages.
- Integration role: supports thread-merging redaction flows by making remapped synthetic tids visible in process trees.
- Risks/study notes: transform errors if `context.synthetic_process` is absent or empty; thread names are synthesized as `"cpu-<tid>"`; class/error strings contain repeated `Syth`/`synthentic` typos, which makes API/searchability rough but not semantic behavior.
