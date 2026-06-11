# Research: sources/llvm-project/llvm/tools/llvm-xray/func-id-helper.h

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/func-id-helper.h`
- Declares `FuncIdConversionHelper`, which holds the binary/instruction-map path, a symbolizer reference, the function-address map, and a mutable cache of resolved names.
- Integration role: shared helper for XRay subcommands that need stable display strings from function IDs. Study note: caching is only for names, not file/line lookups.
