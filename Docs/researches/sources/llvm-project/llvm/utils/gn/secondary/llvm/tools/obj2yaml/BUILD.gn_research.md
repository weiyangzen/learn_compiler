# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/obj2yaml/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/obj2yaml/BUILD.gn`
Builds `obj2yaml` from many format-specific converters (`coff2yaml`, `elf2yaml`, `macho2yaml`, etc.). Deps on `Object`, `ObjectYAML`, DWARF, and CodeView position it as a binary-to-YAML serializer front end. Risk/study: per-format source split suggests independent format logic and broad object-format test coverage needs.
