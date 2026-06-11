# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.h

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.h`
- Purpose: declares the `Analysis` helper that post-processes benchmark clustering output.
- Important symbols: public pass tags `PrintClusters` and `PrintSchedClassInconsistencies`; nested `SchedClassCluster` and `ResolvedSchedClassAndPoints`; helpers for CSV/HTML printing and snippet rendering.
- Dependencies/integration: depends on clustering, disassembly, sched-class resolution, MC instruction metadata, and LLVM error/stream APIs.
- Risks/study notes: template `run()` specializations live in the `.cpp`; header exposes enough structure for analysis pipelines without embedding implementation details.
