# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/independent-load-stores.s

Source group: `group-007172-35de0162128f`
Grouped report: `Docs/researches/groups/group-007172-35de0162128f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/independent-load-stores.s`

Purpose: tests Zen 4 memory-dependence modeling for ten independent read-modify-write memory ops. The same instruction stream is analyzed twice to compare optimistic no-alias behavior with conservative aliasing.

Important symbols/configuration:
- Two `RUN:` lines:
  - default/noalias path checked with `ALL,NOALIAS`
  - `-noalias=false` path checked with `ALL,YESALIAS`
- Instruction stream is ten `addq $44, offset(%r14)` operations at distinct offsets `64..640`; each is both `MayLoad` and `MayStore`.
- Common instruction-table expectations: `1` uOp, latency `6`, throughput `0.67` per instruction, `Block RThroughput: 6.7`.

Dependencies/integration role:
- Depends on `llvm-mca` alias analysis toggle, Zen 4 LSU/load/store/AGU modeling, and timeline output.
- Serves as a behavioral test for how memory disambiguation affects scheduler queueing and total cycles even when per-instruction tables are identical.

Visible study notes:
- `NOALIAS`: `Total Cycles: 675`, `uOps Per Cycle: 1.48`. Timeline shows broad overlap of the ten updates.
- `YESALIAS`: `Total Cycles: 6003`, `uOps Per Cycle: 0.17`. Timeline shows near-serialization, with queue wait rising roughly by 6 cycles per subsequent instruction.
- Resource pressure is heavily on AGUs, LSUs, loads, stores, and evenly split integer ALUs; no FP resources participate.
- The test is really about scheduler/dependence behavior, not instruction decoding, since the instruction table is identical in both runs.

Risks:
- Any change to default alias assumptions or store/load hazard modeling will drastically alter the checked totals.
- The test assumes offset-separated addresses are independent only when aliasing is disabled; it does not prove correctness beyond the visible `llvm-mca` model.
