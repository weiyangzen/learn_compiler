# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lse.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lse.s`
- Purpose: exhaustive MC test for AArch64 Large System Extensions encodings and diagnostics, covering atomic CAS/SWP/LD*/*ST families across byte/halfword/word/dword and acquire/release variants.
- Important symbols/configuration: `llvm-mc` runs under `-mattr=+v8.1a,+lse`, several `-mcpu=` values, `+v8r`, and `+lsui`; `CHECK` lines lock exact encodings, `CHECK-ERROR` locks parser/validator failures.
- Dependencies: assembler feature gating for `lse`; operand validation for GPR width, pair-register rules on `casp`, lane/type rejection for SIMD/scalar non-GPR operands.
- Integration role: regression net for TableGen/decoder/AsmParser changes in atomic instruction aliases, system feature propagation from `-mcpu`, and error text formatting.
- Risks: very large golden file is brittle; duplicated negative cases can hide accidental diagnostic drift; any wording/location change in errors will cascade through many checks.
- Study notes: valid forms consistently use `w`/`x` registers even for `casb/cash`; `casp*` requires even/odd consecutive pairs; negative coverage intentionally rejects `b/h/v` register classes and unsupported feature combinations.
