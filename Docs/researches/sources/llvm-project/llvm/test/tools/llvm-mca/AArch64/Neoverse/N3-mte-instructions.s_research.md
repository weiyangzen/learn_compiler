# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-mte-instructions.s

Source group: `group-007040-f202b55a54fd`
Grouped report: `Docs/researches/groups/group-007040-f202b55a54fd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N3-mte-instructions.s`

Purpose: broad instruction-table regression for AArch64 Memory Tagging Extension support on Neoverse N3. It covers tag generation/manipulation, pointer subtraction/check helpers, tagged stores in many addressing modes, and tagged loads/global memory operations.

Important symbols/configuration: visible opcode groups are `irg`, `addg`, `subg`, `gmi`, `subp/subps`, `stg/stzg`, `st2g/stz2g`, `stgp`, `ldg`, `ldgm`, `stgm`, and `stzgm`, with plain, pre-indexed, and post-indexed forms plus `sp`/`xzr` variants. Checked columns include `MayLoad`, `MayStore`, and `HasSideEffects (U)` in addition to uOps/latency/throughput, which matters here because many forms update base registers or have architectural side effects.

Dependencies/integration role: depends on `%p/../Inputs/mte-instructions.s`, `llvm-mca`, and `FileCheck`. It is a detailed scheduling/resource contract for N3’s handling of MTE instructions, not a semantic execution test.

Risks: this is a large, high-churn table. The most failure-prone distinctions are plain store forms at `2` uOps versus writeback forms at `3`, `ldg` at `2` uOps and `5` latency versus `ldgm` at `1` uOp and `4` latency, and the exact placement of `U` markers. Resource usage is also heavily structured: tag-manipulation ALU ops consume scalar/address units, while tagged memory ops spread across `N3UnitD`, `N3UnitL01`, `N3UnitM0/M1`, and `N3UnitS`; vector units are unused throughout.

Study notes: this file is a good map of how LLVM’s N3 model decomposes MTE instructions into address-generation, load/store, and side-effect pieces. The checked `sp` and `xzr` cases show the test is also guarding operand-specific encoding coverage, not just generic opcode classes.
