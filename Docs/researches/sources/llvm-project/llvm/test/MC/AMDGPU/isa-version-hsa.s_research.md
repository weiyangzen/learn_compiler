# Research: sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-hsa.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/isa-version-hsa.s`
- Purpose: target-ID compatibility test for `.amdgcn_target` under HSA OSABI.
- Important symbols/config: same source assembled under unknown, HSA, and PAL triples with varying `-mcpu`; only HSA+gfx802 is accepted.
- Dependencies: target-id parser and triple/CPU consistency checks.
- Integration role: ensures textual target directives cannot silently mismatch command-line target selection.
- Risks/study notes: diagnostic wording is central; file distinguishes “target id mismatch” from generic option errors.
