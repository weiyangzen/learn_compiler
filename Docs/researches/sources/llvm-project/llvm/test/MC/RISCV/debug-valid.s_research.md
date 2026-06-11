# Research: sources/llvm-project/llvm/test/MC/RISCV/debug-valid.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/debug-valid.s`
- Purpose: validates encoding and disassembly of the debug return instruction `dret`.
- Important symbols/config: checks `-show-encoding` on both `riscv32` and `riscv64`, plus object/disassembly round-trip; expected encoding is `[0x73,0x00,0x20,0x7b]`.
- Dependencies/integration: hits the privileged/debug instruction definitions in the RISC-V MC backend.
- Risks/study notes: tiny but important regression guard for a non-base privileged opcode that could be broken by decoder table changes.
