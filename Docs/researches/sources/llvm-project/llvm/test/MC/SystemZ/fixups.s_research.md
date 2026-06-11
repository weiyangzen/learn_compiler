# Research: sources/llvm-project/llvm/test/MC/SystemZ/fixups.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups.s`
- Purpose: large relocation and fixup conformance suite for SystemZ, spanning PC-relative branches/calls, GOT/PLT/TLS relocations, symbolic displacements across many address forms, immediate fixups of multiple widths, and data relocations.
- Important symbols/configuration: multiple RUN lines for `--show-encoding`, `llvm-readobj -r`, `llvm-readelf -s`, and `llvm-objdump -d`; covers `larl`, `brasl`, `bras`, many displacement classes (`BD12`, `BD20`, `BDX12`, `BDX20`, `BD12L4`, `BD12L8`, `BDR12`, `BDV12`), immediate fixups `U8/S8/U16/S16/U32/S32`, GOT/PLT/TLS suffixes like `@got`, `@plt`, `@indntpoff`, `@ntpoff`, `@dtpoff`, `@tlsldm`, `@tlsgd`.
- Dependencies: assembler fixup creation, ELF relocation lowering, TLS relocation typing, disassembler output for resolved local deltas, and symbol table typing for TLS symbols.
- Integration role: this is the main ABI-facing MC regression file for SystemZ relocations. It links assembler syntax, internal fixup kinds, object relocations, and final disassembly.
- Risks: very brittle and dense; any relocation naming or offset change breaks many checks; only visible source-side coverage, not linker resolution behavior.
- Study notes: the inline section headers are a practical taxonomy of SystemZ operand/fixup classes. This file is the best prompt-local reference for how LLVM names and lowers each fixup family.
