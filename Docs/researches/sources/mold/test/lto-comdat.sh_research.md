# Research: sources/mold/test/lto-comdat.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-comdat.sh`
Purpose: checks LLVM LTO handles duplicated COMDAT globals correctly. Important symbols/config: handcrafted LLVM IR defines COMDAT global `@foo` in two bitcode files; consumer prints `42`. Dependencies/integration: clang/LLVM-only path, bitcode-level COMDAT merging. Risks/study notes: useful for ABI/tooling because COMDAT dedup is core to template/inline semantics.
