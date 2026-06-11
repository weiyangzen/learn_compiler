# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3.s

Source group: `group-006761-b26fca5099f5`
Grouped report: `Docs/researches/groups/group-006761-b26fca5099f5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3.s`
- Purpose: same VOP3 coverage as the fake16 file, but for `+real-true16`, validating sub-dword true16 syntax and its encoding/disassembly behavior on GFX1170.
- Important configuration: `RUN:` lines flip to `-mattr=+real-true16`; destination and source operands use lane-qualified syntax such as `v1.l`, `v5.h`, `v255.h`.
- Important symbols/instruction families: the file mirrors the fake16 instruction families, but explicitly exercises lane addressing and lane-sensitive encoding features, especially `op_sel` inference from `.l`/`.h` operands on `f16` instructions.
- Dependencies and visible integration points: still depends on `llvm-mc`, `%extract-encodings`, and `FileCheck`, but the visible contract now includes canonical disassembly choices like rewriting mixed high/low-lane operands into canonical `op_sel:[...]` forms.
- Integration role: this is the assembler/disassembler acceptance test for the real true16 surface, ensuring the frontend syntax for half-lane operands maps onto the same underlying VOP3 machinery without ambiguity.
- Risks/study notes: this file is the best place to study how lane qualifiers collapse into explicit `op_sel` bits; several cases intentionally show canonicalized output rather than exact source spelling, so failures here often indicate printer/canonicalization regressions, not just encoder bugs.
