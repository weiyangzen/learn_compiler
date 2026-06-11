# Research: sources/llvm-project/llvm/test/MC/AMDGPU/misaligned-vgpr-tuples-err.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/misaligned-vgpr-tuples-err.s`
- Purpose: negative test for tuple alignment and register-class legality on `gfx90a`.
- Important configuration: assembly must fail; `FileCheck` matches specific operand-position errors and one explicit register-class diagnostic: `vgpr tuples must be 64 bit aligned`.
- Important symbols/cases: misaligned `v[1:2]`, `v[1:3]`, `v[1:4]`, invalid ACCVGPR destinations for memory/image ops, illegal image tuple widths, bad `image_atomic_*` coordinate tuples, and MFMA tuple misalignment.
- Dependencies/integration: depends on operand parser normalization plus backend register-class validators for memory, image, arithmetic, and MFMA instructions.
- Risks/study notes: this file is a focused guard against silent tuple-rounding or lax alignment acceptance. It also shows that some failures are caught as generic invalid operands while others surface as a more specific register-class error, which matters when changing validator layering.
