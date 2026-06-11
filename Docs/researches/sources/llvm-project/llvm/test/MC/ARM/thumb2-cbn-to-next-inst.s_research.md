# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-cbn-to-next-inst.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-cbn-to-next-inst.s`
Purpose: verifies `cbz`/`cbnz` targeting the immediately following instruction are rewritten to `nop` when the encoding cannot represent zero-distance branches. Important labels are `start`, `L1`–`L4`, and the disassembly asserts both rewritten NOPs and valid nearby branches. Risk: relaxation/canonicalization bugs here affect control-flow semantics subtly.
