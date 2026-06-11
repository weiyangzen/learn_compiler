# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/MachO/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/MachO/BUILD.gn`
Builds the Mach-O backend as `lldMachO`, again with generated option parsing and many Mach-O-specific sources. Notably it includes `//libunwind/include`, hinting at unwind info parsing/generation needs; integration is into `lld`, and risk is platform-specific dependency and ABI sensitivity around unwind/object format behavior.
