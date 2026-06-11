# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/dynamic-section-arch-tags.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/dynamic-section-arch-tags.yaml`
Purpose: validates architecture-specific `.dynamic` tag name decoding for MIPS, Hexagon, PPC, PPC64, AArch64, and RISC-V, plus rejection when a numerically-colliding tag name from the wrong architecture is used. Important symbols are the various `DT_*` enums under `Entries`; risk is machine-sensitive enum tables leaking across architectures.
