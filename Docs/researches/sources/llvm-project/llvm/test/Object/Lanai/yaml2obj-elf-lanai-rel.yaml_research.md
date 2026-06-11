# Research: sources/llvm-project/llvm/test/Object/Lanai/yaml2obj-elf-lanai-rel.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Lanai/yaml2obj-elf-lanai-rel.yaml`
Purpose: verifies that `yaml2obj` can build a Lanai ELF32 relocation section covering several Lanai relocation kinds and that `llvm-readobj` prints them correctly. Important symbols are `.text`, global `main`, and relocation enums `R_LANAI_32`, `NONE`, `21`, `21_F`, `25`, `HI16`, `LO16`; integration is `yaml2obj` to `llvm-readobj -r`. Study note: this is essentially an enum coverage test for Lanai relocation printers/parsers.
