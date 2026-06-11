# Research: sources/llvm-project/llvm/test/MC/AMDGPU/labels-branch-gfx9.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/labels-branch-gfx9.s`
- Purpose: positive branch/call fixup test on gfx9 for `s_call_b64`.
- Important symbols/config: forward and backward references between `loop_start` and `loop_end`; checks both textual fixup kind `fixup_si_sopp_br` and final disassembly encodings.
- Dependencies: label fixups, relocation resolution, gfx9 disassembler/printer.
- Integration role: verifies PC-relative branch offset computation for call-like SOPP instruction forms on gfx9.
- Risks/study notes: forward/backward pair makes off-by-one errors visible immediately.
