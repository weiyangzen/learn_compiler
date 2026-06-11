# Research: sources/llvm-project/llvm/test/MC/RISCV/zibi-long-conditional-jump.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-long-conditional-jump.s`
Purpose: relaxation/expansion behavior for `beqi`/`bnei` when branch targets are in range vs out of range. In-range cases stay single instructions, while out-of-range cases invert the branch and emit `jal zero, ...`; dependencies are `+experimental-zibi`, optional `+relax`, `.fill`, and objdump disassembly; study note: this file is about instruction selection after range analysis, not raw encodings.
