# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-mmx.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-mmx.s`
Purpose: broad MMX scheduling regression spanning moves, packs, arithmetic, comparisons, shifts, unpacks, logic, and `emms`. Important coverage: `emms` is modeled as a heavy 10-uOp side-effecting instruction; most MMX ALU ops are 1 uOp reg / 2 uOps mem, while pack and some multiply-style ops are more expensive, and MMX stores carry `MayStore` side effects. Dependencies/integration: protects old x87/MMX-related scheduler tables that are easy to neglect. Risks/study notes: this file mixes very different instruction classes, so it is one of the best sources here for spotting uneven legacy-model maintenance; `emms`, `movd/movq` store forms, and pack/multiply families are the nontrivial cases.
