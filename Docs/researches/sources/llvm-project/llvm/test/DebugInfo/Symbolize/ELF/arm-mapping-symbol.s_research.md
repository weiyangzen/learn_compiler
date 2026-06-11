# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/arm-mapping-symbol.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/arm-mapping-symbol.s`
- Purpose: ARM/Thumb variant of mapping-symbol filtering.
- Important symbols/config: builds twice, once for `armv7-none-linux` and once for `thumbv7-none-linux`; checks `$a`/`$d` for ARM and `$t`/`$d` for Thumb; symbolizer should return `foo` for mapped addresses.
- Dependencies/integration: assembler mode affects which mapping symbol prefix appears.
- Risks/study notes: dual-triple coverage matters because ARM and Thumb use different code mapping markers.
