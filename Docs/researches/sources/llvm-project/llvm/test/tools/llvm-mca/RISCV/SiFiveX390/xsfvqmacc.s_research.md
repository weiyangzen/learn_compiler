# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvqmacc.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvqmacc.s`
- Purpose: regression for X390 quad/matrix-style vector MAC instructions from two extension flags: `+xsfvqmaccqoq,+xsfvqmaccdod`.
- Important symbols/config: two opcode families are covered, `sf.vqmacc.2x8x2` and `sf.vqmacc.4x8x4`, each swept across LMUL settings via `vsetvli zero, zero, e8, ...`.
- Dependencies/integration: validates `llvm-mca` tables against the SiFive X390 resource model, especially `VA1`, `VA1OrVA2`, and `VCQ`.
- Risks/study notes: both instructions keep latency 8, but throughput/resource occupancy scale with LMUL. `4x8x4` is cheaper at smaller LMUL (`mf2` starts at throughput `1.00`) than `2x8x2` (`m1` starts at `2.00`), so this file encodes relative cost differences between related vendor ops.
