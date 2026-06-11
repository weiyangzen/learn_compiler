# Research: sources/llvm-project/llvm/test/MC/RISCV/fixups-compressed.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fixups-compressed.s`
- Purpose: validates that local compressed control-flow fixups resolve fully without residual relocations.
- Important symbols/config: uses `+c` and tests `c.j`, `c.jal`, `c.beqz`, `c.bnez`; `CHECK-REL-NOT: R_RISCV` asserts no relocations survive.
- Dependencies/integration: exercises compressed branch/jump encoders, fixup resolution, and local label handling.
- Risks/study notes: this is a “fully resolvable in assembly” test. It guards against regressions where compressed fixups unnecessarily spill into reloc tables.
