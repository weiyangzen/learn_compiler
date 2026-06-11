# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z16.s

Source group: `group-006947-617b5fb75a6b`
Grouped report: `Docs/researches/groups/group-006947-617b5fb75a6b_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z16.s`
- Purpose: positive z16 assembler/encoding regression suite. Unlike the previous files, it only runs with `-mcpu=z16`, so it is testing the strict z16 feature surface rather than a paired architectural alias level.
- Important configuration: exact edge-case displacement coverage for 12-bit and signed 20-bit memory forms; optional immediate defaults in many vector instructions; exact-byte verification with `FileCheck`.
- Important symbols/instruction groups: new scalar/control forms `lbear`, `stbear`, `lpswey`, `nnpa`, `qpaci`, `rdp`; new vector conversion/normalization families `vcfn`, `vclfnl`, `vclfnh`, `vcnf`, `vcrnf`; decimal/count/packing helpers `vclzdp`, `vpkzr`, `vupkzh`, `vupkzl`; rounding/scaling families `vcsph`, `vschp`, `vschsp`, `vschdp`, `vschxp`, `vscshp`, `vsrpr`.
- Dependencies: LLVM SystemZ instruction definitions for z16 feature gating, immediate packing, vector register parsing, and canonical printing of optional operands. `rdp` also exercises mixed required/optional register-plus-immediate forms.
- Integration role: this file extends the MC backend’s regression net into z16-specific decimal floating-point and vector normalization support, plus a few architectural control instructions. It is directly relevant to assembler correctness and emitted machine-code stability for the newest ISA subset in view.
- Risks: coverage is again positive-only. Several repeated checks appear to exist mainly to validate omitted optional operands versus explicit zero operands, which is useful but increases brittleness. Because there is no `arch14` companion run here, any intended compatibility alias at a higher architectural name is not verified in this file.
- Study notes: the clearest theme is optional-operand encoding. Many `vsch*`, `vcfn`-family, and `rdp` examples show how omitted trailing immediates default to zero yet still must print canonically. This file is a good reference for z16 vector decimal-normalization encodings and their immediate-field layouts.
