# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-forwarding.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-forwarding.s`
Purpose: forwarding and dependency-latency regression for `c1-premium`, using llvm-mca timeline mode instead of instruction tables. It tests whether producer-to-consumer chains retire with the expected queue waits, execution lengths, and block throughput.

Important symbols/configuration: `RUN: llvm-mca -mtriple=aarch64 -mcpu=c1-premium -mattr=+sve2-aes,+sve2-sha3,+sve2-sm4 --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2 < %s | FileCheck %s`. The file is partitioned by many `LLVM-MCA-BEGIN/END` regions such as `madd`, `smaddl`, `fmadd`, `saba`, `sdot`, `smmla`, `fmla`, `bfdot`, `bfmmla`, `crc32b`, plus many SVE/SVE2 predicate and vector forms (`cdot`, `cmla`, `sel`, predicate logical ops, etc.). Checks assert region-level totals, per-instruction timeline rows, and average wait times.

Dependencies/integration role: depends on llvm-mca timeline formatting, FileCheck, and enabled target features via `-mattr`. This is the most integration-heavy scheduling test in the subset: it verifies not just nominal latency but actual forwarding behavior through dependency chains across integer, FP, Neon, SVE, BF16, I8MM, CRC, and predicate pipelines.

Risks/study notes: extremely brittle because any change in scheduler heuristics, forwarding tables, issue order, or even timeline text formatting will break it. It is also dense: many regions intentionally vary only the final self-dependent operand to expose forwarding penalties. Best study approach is by family: scalar integer (`madd`/`smaddl`), FP (`fmadd`/`fmla`), vector dot/matrix ops (`sdot`/`smmla`/`bfdot`/`bfmmla`), then SVE predicate ops (`brkn`, `sel`, `and`, `eor`, etc.) to compare dependency sensitivity.
