# Research: sources/llvm-project/llvm/test/MC/MachO/invalid-section-index.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/invalid-section-index.s`
Purpose: negative stress test for Mach-O’s 255-section index limit on arm64 Darwin. It deliberately emits more than 255 sections (`sect0` through `sect257`) and expects `Too many sections!` followed by `Invalid section index!` errors. Study note: this is object-format limit enforcement, and the enormous repetitive body exists solely to cross the boundary.
