# Research: sources/mold/test/lto-mixed-gcc-fat.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-mixed-gcc-fat.sh`
Purpose: regression for mixed LLVM IR and GCC FAT LTO object links. Important symbols/config: Clang-built `main.o`, GCC FAT `foo.o`; final executable runs. Dependencies/integration: GCC FAT objects should degrade to regular ELF when LLVM plugin is active. Risks/study notes: comments state the precise intended fallback behavior.
