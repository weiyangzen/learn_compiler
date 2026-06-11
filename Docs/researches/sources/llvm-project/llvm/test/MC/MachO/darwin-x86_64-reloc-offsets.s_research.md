# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc-offsets.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc-offsets.s`
Purpose: exhaustive test of x86_64 `SIGNED`, `SIGNED_1`, `SIGNED_2`, and `SIGNED_4` relocation kinds for RIP-relative memory operands with varying addends. It compares external symbol `_d` against local labels `L0` and `L1`, showing that local relocations use section-based references and must choose the right signed subtype to preserve the linker-visible addend. Integration role: this is a detailed ABI conformance test for x86_64 relocation encoding.
