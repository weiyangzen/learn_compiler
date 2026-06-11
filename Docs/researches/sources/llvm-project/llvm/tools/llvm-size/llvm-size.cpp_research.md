# Research: sources/llvm-project/llvm/tools/llvm-size/llvm-size.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-size/llvm-size.cpp`
- Full implementation of `llvm-size` across ELF, Mach-O, archives, and universal binaries. Supports Berkeley, SysV, and Darwin formats; radix control; Mach-O arch selection; and total aggregation.
- Important symbols: `printObjectSectionSizes`, `printDarwinSectionSizes`, `printDarwinSegmentSizes`, `checkMachOAndArchFlags`, `printFileSectionSizes`, and numerous global state accumulators. Dependencies include `Object`, `Archive`, `MachOUniversalBinary`, tablegen-generated options, and `WithColor` diagnostics. Risks/study notes: behavior is heavily format- and platform-conditional; global mutable state makes control flow dense; ELF “common” handling is opt-in; despite many recoverable errors, the tool often continues across archive members/slices.
