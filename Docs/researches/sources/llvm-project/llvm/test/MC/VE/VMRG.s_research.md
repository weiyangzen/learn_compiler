# Research: sources/llvm-project/llvm/test/MC/VE/VMRG.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VMRG.s`
Vector merge `vmrg` / `vmrg.w` with scalar, immediate, or vector source forms plus masks. Dependencies are vector/scalar mixed operand parsing and width-mode bits. Role is a logical/packing instruction anchor. Risk is mostly canonical disassembly differences (`vmrg.l` vs `vmrg`).
