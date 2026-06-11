# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop1.s

Source group: `group-006854-9ab0ba5175f0`
Grouped report: `Docs/researches/groups/group-006854-9ab0ba5175f0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop1.s`
- Purpose: exhaustive positive encode/disassemble test for GFX13 SOP1 scalar instructions.
- Configuration: two RUN lines assemble for `gfx1310`, show encodings, then round-trip through `%extract-encodings` and `llvm-mc -disassemble`; comments at the top define operand classes such as `<SREG32>`, `<SREG64>`, `<SRC32>`, and `<SRC64>`.
- Important symbols/configuration: the file systematically exercises special registers (`vcc_lo`, `exec_lo`, `m0`, `null`, `vcc`, `exec`), literal immediates (`0`, `0.5`, hex literals), saveexec/wrexec variants, barrier ops, sendmsg-return ops, and scalar conversion/math ops.
- Dependencies: AMDGPU MC assembler/disassembler, canonical register naming, literal encoding rules, and `FileCheck` formatting. The `GFX13-ASM` vs `GFX13-DIS` split shows that assembly syntax and canonical disassembly spelling can differ, e.g. raw `0x1234` becoming `sendmsg(52, 0, 0)`.
- Integration role: this is effectively a specification-by-example for legal SOP1 operand classes and emitted bytes on GFX13, useful to backend, assembler, and disassembler development.
- Risks: very large generated files are brittle under formatting or pretty-printer changes; the top operand-class comment is essential study material because the rest of the file assumes that grammar rather than re-explaining it.
