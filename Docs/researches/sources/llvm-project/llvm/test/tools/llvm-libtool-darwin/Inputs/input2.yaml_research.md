# Research: sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/input2.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/input2.yaml`
Purpose: second Mach-O object fixture, analogous to `input1.yaml`, but exporting `_symbol2` and containing a slightly larger text payload. Dependencies and role are the same: another deterministic object member for libtool/darwin tests. Study note: the trailing empty string-table entry and different code size provide slight variation in object layout.
