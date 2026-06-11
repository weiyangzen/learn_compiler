# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicli-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicli-valid.s`
Positive coverage for `Xqcicli` encodings and disassembly. It samples all main mnemonics (`lieq`, `lige`, `lilt`, `line`, unsigned forms, and immediate-compare variants) with representative signed and unsigned immediates, proving the custom 32-bit encodings round-trip through `llvm-mc` and `llvm-objdump`. Integration role is baseline encode/decode regression coverage. Risk: no relocation or alias behavior is tested here; study note: all immediates are small, consistent with this extension being a compact predicated-load family.
