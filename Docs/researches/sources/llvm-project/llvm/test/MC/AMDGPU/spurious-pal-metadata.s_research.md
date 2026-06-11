# Research: sources/llvm-project/llvm/test/MC/AMDGPU/spurious-pal-metadata.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/spurious-pal-metadata.s`
- Purpose: Regression test that plain `amdhsa` assembly/object emission does not create unintended PAL metadata/note sections.
- Important symbols/config: Uses assembly and object dumping; checks `ASM-NOT: pal_metadata` and `OBJDUMP-NOT: section .note`.
- Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`; target is `amdgcn--amdhsa` with `fiji`.
- Integration role: Guards object-format cleanliness, preventing backend metadata leakage into the wrong ABI flavor.
- Risks: Small backend emission changes can silently add note sections; this is ABI/output-shape sensitive, not instruction sensitive.
- Study notes: Minimal file but important for object producer behavior, not assembler syntax.
