# Research: sources/llvm-project/llvm/test/MC/X86/FMA-32.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/FMA-32.s`
- Purpose: Large 32-bit AVX/FMA encoding regression matrix.
- Important symbols/config: Uses `llvm-mc`+`FileCheck` to validate many FMA families: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, `vfmaddsub*`, `vfmsubadd*`, across `132/213/231` operand-order variants, `pd/ps/sd/ss`, and XMM/YMM widths where applicable.
- Dependencies: X86 MC VEX/FMA instruction tables, AT&T operand-order parsing, scalar/vector width handling, memory addressing encoder.
- Integration role: This is a broad regression net for the X86 assembler’s FMA opcode selection and operand-order-sensitive encoding, especially important because `132/213/231` forms differ only by opcode map choice.
- Risks: Coverage is wide but still encoding-only. Immediate-free instruction space means most risk is operand-order confusion; this file helps, but no invalid-form or parser ambiguity tests are shown.
- Study notes: The file is best read as an opcode matrix: mnemonic family, order suffix, element type, width, and addressing mode. It is a strong reference for how LLVM’s MC layer distinguishes nearly identical FMA spellings by exact opcode bytes.
