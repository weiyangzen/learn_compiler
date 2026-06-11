# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/ObjectFile/PECOFF/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/ObjectFile/PECOFF/BUILD.gn`
Builds the PE/COFF object-file plugin and generates plugin property defs. It depends on Core/Host/Symbol/Target plus LLVM BinaryFormat/TargetParser, and on Windows links `dbghelp.lib` for minidump writing; study should note both object parsing and ancillary dump support live here.
