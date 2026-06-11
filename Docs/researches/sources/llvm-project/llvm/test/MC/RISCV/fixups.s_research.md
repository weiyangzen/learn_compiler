# Research: sources/llvm-project/llvm/test/MC/RISCV/fixups.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fixups.s`
- Purpose: positive test for assembler-resolved RISC-V fixups and call relaxations within one compile unit.
- Important symbols/config: covers `%hi/%lo`, `%pcrel_hi/%pcrel_lo`, direct `jal`/branches, and `call func` expansions to `auipc`/`jalr`; `CHECK-REL-NOT: R_RISCV` ensures full resolution.
- Dependencies/integration: central integration test for constant splitting, PC-relative pairs, local control-flow fixups, and pseudo-call lowering when relaxation is effectively not needed.
- Risks/study notes: especially useful for understanding sign-adjusted high/low decomposition and long-distance call materialization without leaving relocations behind.
