# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse4a.s

Source group: `group-007088-40cc4a2f3ef7`
Grouped report: `Docs/researches/groups/group-007088-40cc4a2f3ef7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse4a.s`
- Purpose: narrow AMD SSE4a coverage for `extrq`, `insertq`, and non-temporal scalar stores `movntsd/movntss`.
- Important configuration: same `llvm-mca` plus `FileCheck` scaffold; both register and immediate forms of `extrq`/`insertq` are present.
- Dependencies and integration role: this guards a small, extension-specific part of the X86 scheduler model, ensuring the backend assigns consistent single-uOp costs to the bitfield insert/extract forms and store pressure to the `movnt*` instructions.
- Risks and study notes: extension-specific tests like this can regress quietly if feature gating or asm-printing changes; the notable pattern is that `extrq/insertq` are symmetric and cheap here, while `movntsd/movntss` behave like lightweight store-only operations.
