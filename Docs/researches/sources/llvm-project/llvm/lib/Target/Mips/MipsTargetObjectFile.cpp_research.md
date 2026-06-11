# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.cpp`
- Purpose: implements MIPS ELF section placement rules, especially `.sdata`/`.sbss` small-section handling and TLS debug expressions.
- Important symbols/config: hidden CLI knobs `mips-ssection-threshold`, `mlocal-sdata`, `mextern-sdata`, `membedded-data`; creates `SmallDataSection` and `SmallBSSSection` with `SHF_MIPS_GPREL`; core logic is `IsGlobalInSmallSection*`, `SelectSectionForGlobal`, `IsConstantInSmallSection`, and `getDebugThreadLocalSymbol`.
- Dependencies/integration: depends on `MipsSubtarget::useSmallSection()`, `MipsTargetMachine`, ELF section kinds, and IR global metadata; controls whether accesses can use gp-relative addressing.
- Risks/study notes: explicit section placement overrides heuristics; unsized extern types are conservatively excluded; comments note ABI-sensitive behavior such as zero-sized objects not counting as small data.
