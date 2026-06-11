# Research: sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/input1.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/input1.yaml`
Purpose: Mach-O/YAML object fixture defining one text section and one exported symbol `_symbol1`. Important fields are `filetype: MH_OBJECT`, one `LC_SEGMENT_64`, one `LC_SYMTAB`, and the small function body bytes. Dependencies are `yaml2obj` and Darwin archive/libtool tests. Integration role: baseline one-symbol object member for archive creation/merging scenarios. Risk/study note: exact offsets and sizes matter if tests inspect raw layout.
