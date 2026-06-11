# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-mmx.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-mmx.s`
- Purpose: large coverage set for MMX moves, packs, arithmetic, compares, shifts, unpacks, boolean ops, and `emms`.
- Important symbols/configuration: mixes register, memory, immediate-shift, and store forms; `emms` is modeled as very expensive and side-effecting, while many MMX ALU ops are cheap but vary between port-1/5, port-0, or port-5-heavy execution.
- Dependencies/integration: validates legacy MMX scheduling/resource tables and interaction between MMX register moves and memory/store semantics.
- Risks: legacy MMX instructions often share backend code with SSE integer ops or special move/transition logic; `emms`, store forms, and boolean-throughput values (`0.33`) are likely brittle points.
- Study notes: this file shows the widest range of MMX behavior, from trivial moves to multi-uOp pack/multiply instructions, and is a good map of which MMX ops are still explicitly modeled.
