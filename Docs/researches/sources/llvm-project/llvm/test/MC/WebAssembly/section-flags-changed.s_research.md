# Research: sources/llvm-project/llvm/test/MC/WebAssembly/section-flags-changed.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/section-flags-changed.s`
Purpose: negative test that reopening a section with different flags is rejected. Important symbol is `foo`; after defining `.foo` with `"S"`, the second `.section .foo,"",@` must error with the expected previous flags value. Risk: error text includes the computed flag mask `0x1`. Study note: this protects MC section-uniquing semantics rather than Wasm-specific codegen.
