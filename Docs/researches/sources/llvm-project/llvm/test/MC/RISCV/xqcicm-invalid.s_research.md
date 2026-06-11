# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicm-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicm-invalid.s`
Negative MC coverage for Qualcomm conditional-move instructions (`qc.c.mveqz`, `qc.mv*`, `qc.mv*i`, unsigned immediate forms). It checks operand count, invalid non-register operands, signed immediate range `[-16,15]` for signed forms, unsigned `[0,31]` for `mvltui`/`mvgeui`, and feature gating. Integration role is operand validation for both compressed and full-width encodings. Risk: the file uses mixed `CHECK-PLUS`/`CHECK-IMM`/`CHECK-EXT` prefixes; a bad prefix setup or diagnostic wording drift breaks many cases. Study note: `qc.c.mveqz` is treated as a compressed pattern of the immediate-equality form.
