# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-mmx.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-mmx.s`
- Purpose: large MMX-era coverage file spanning moves, packing/unpacking, arithmetic, shifts, compares, and `emms`.
- Important symbols/config: includes special cases such as `emms` (10 uOps, side-effecting), MMX<->GPR moves, and both immediate and register-controlled shifts.
- Dependencies/integration: exercises legacy MMX instruction decoding, MMX/X87 state-transition instructions, memory folding, and SKX scheduling of old vector integer ops.
- Risks/study notes: this is legacy-heavy and likely the most fragile area if backend support is simplified. `emms`, store forms, and MMX/GPR transfer ops are the nontrivial parts to study first.
