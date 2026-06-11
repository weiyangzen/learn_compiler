# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-forwarding.s

Source group: `group-007031-38646f077a81`
Grouped report: `Docs/researches/groups/group-007031-38646f077a81_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-forwarding.s`

Purpose: a focused `llvm-mca` timeline test for forwarding behavior on TSV110. The `RUN:` line disables instruction-info/resource-pressure output and enables `--timeline --iterations=1`, so the file checks dependency timing rather than static tables.

Important symbols/configuration: two named regions are delimited with `# LLVM-MCA-BEGIN/END`: `madd nobypass` and `madd bypass`. Region 1 uses `mul` followed by dependent `add`s. Region 2 uses `mul` followed by dependent `madd`s. The `CHECK` block validates per-region totals, block reciprocal throughput, timeline rows (`D/e/E/R` stages), and average queue wait times.

Dependencies/integration role: depends on `llvm-mca` region markers, the TSV110 scheduling/forwarding model, and `FileCheck`. In the suite this complements the big static table test by verifying a microarchitectural property: whether producer/consumer pairs receive modeled forwarding and how that affects scheduler wait.

Risks: interpretation is subtle. The “bypass” region still takes more total cycles (`13` vs `10`) because chained `madd` operations are intrinsically longer than `add`, even though the first dependent `madd` waits less than the first dependent `add`. That means the test is easy to misread if only total cycles are compared. It is also narrowly targeted: one dependency shape, one iteration, one CPU, so it will not catch other forwarding-path regressions.

Study notes: the key evidence is in the timeline and wait-time deltas, not the headline cycle count. `mul -> add` shows long scheduler stalls before each `add`; `mul -> madd` reduces the early wait (`2` and `3` cycles for the first two `madd`s) but the final self-dependent `madd x0, x0, x0, x0` still serializes heavily. Read this file as a forwarding-path probe, not a general performance ranking of `add` versus `madd`.
