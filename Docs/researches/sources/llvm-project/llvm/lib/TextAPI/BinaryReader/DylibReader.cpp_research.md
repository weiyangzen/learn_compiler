# Research: sources/llvm-project/llvm/lib/TextAPI/BinaryReader/DylibReader.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/BinaryReader/DylibReader.cpp`
- Purpose: reads Mach-O dylibs/universal binaries and converts them into TextAPI `Records`/`InterfaceFile` data, optionally enriching with DWARF source locations.
- Important symbols/config: `constructTriples` infers Apple triples from load commands; `readMachOHeader` fills binary attributes; `readSymbols` merges export trie and symbol table into `RecordsSlice`; `readFile` handles thin/fat binaries; `accumulateSourceLocFromDSYM` and `accumulateLocs` harvest declaration locations from DWARF.
- Dependencies/integration/risks/study notes: depends on Mach-O object APIs, universal binaries, DWARF, `Triple`, `InterfaceFile`, `RecordsSlice`, and `TextAPIError`. Risks include partial-symbol disagreement between export trie and nlist, platform inference from legacy load commands, ignored/consumed errors when probing DSYMs or fat members, and Apple-platform-only assumptions throughout.
