# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf.s`
- Purpose: positive encoding/disassembly coverage for SME2 `scvtf` from SVE integer vectors to SVE floating-point vectors, in 2-vector and 4-vector list forms.
- Important symbols/configuration: standard positive MC harness with encoding, disassembly, non-SME2 rejection, unknown-op checks, and encode/decode round-trip; all visible cases are `.s`-typed lists.
- Dependencies: SME2 opcode definitions for `scvtf` list forms, list-register encodings, and disassembler pretty-printing for brace ranges and comma forms.
- Integration role: verifies the backend accepts canonical list-to-list conversion syntax and emits stable textual form across assembler and objdump.
- Risks: visible coverage is only for `.s`; if other widths exist elsewhere, this file does not protect them. It is also narrower than `mova.s`, so omissions in uncommon register/list combinations would not be caught here.
- Study notes: the main distinction to learn is the encoding difference between `{z0.s, z1.s}` style and `{z0.s - z3.s}` style; the source and destination lists otherwise move in lockstep.
