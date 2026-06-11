# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-lzcnt.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-lzcnt.s`
- Purpose: verifies `lzcnt` for word/dword/qword, register and memory operands.
- Important symbols/config: all reg forms are 1 uOp, 3-cycle latency, 1.0 throughput; memory forms add one load uOp and 5 cycles.
- Dependencies/integration: depends on BMI/LZCNT decoding and the SKX integer scheduler; port pressure is entirely on port 1 for reg forms.
- Risks/study notes: this file closely parallels `popcnt` and `tzcnt`; useful for spotting unintended divergence among count-type instructions.
