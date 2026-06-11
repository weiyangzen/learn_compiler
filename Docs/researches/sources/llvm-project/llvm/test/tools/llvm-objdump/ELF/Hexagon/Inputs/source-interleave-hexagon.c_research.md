# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/Inputs/source-interleave-hexagon.c

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/Inputs/source-interleave-hexagon.c`
Purpose: source file used by Hexagon source/line interleave tests. It defines global `a`, helper `foo`, and `main` with a pointer dereference so the compiler emits nontrivial source-to-code mapping. Integration role is as an input artifact, not a direct test; risk is that changing this source alters many golden line mappings.
