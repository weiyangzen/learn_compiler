# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/lit.local.cfg`
Purpose: top-level lit feature discovery for exegesis tests. Important bits: helper functions `can_execute_generated_snippets` and `can_use_perf_counters`, runtime probing via `subprocess.call` to `llvm-exegesis`, and dynamic feature registration such as `exegesis-can-measure-latency`, `...-uops`, and `...-latency-lbr`. Dependencies/integration: this file controls most `REQUIRES` gates throughout the exegesis tree. Risks/study notes: test availability depends on host triple, “native” feature, tool presence, libpfm/perf permissions, and successful runtime probing.
