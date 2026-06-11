# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/include/lldb/API/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/include/lldb/API/BUILD.gn`
Generates `SBLanguages.h` from `llvm/BinaryFormat/Dwarf.def` using an LLDB script. This is a public-API generation step for SB language enums, and the key risk is that it depends on the external script and DWARF definition format remaining stable.
