# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-actmon.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-actmon.s`
- Purpose: large coverage set for Armv8.4-A Activity Monitors system registers, including readable/writable classification.
- Important symbols/configuration: positive run under `+v8.4a`; `CHECK-RO` asserts some registers are read-only on write (`AMCFGR_EL0`, `AMCGCR_EL0`, `AMEVTYPER0*`); `CHECK-ERROR` asserts all names are unknown without v8.4a.
- Dependencies: extensive sysreg table entries and access-permission metadata.
- Integration role: regression suite for the Activity Monitor sysreg namespace, especially important because it spans many consecutively encoded register names.
- Risks: large table is maintenance-heavy; numbering like `AMEVCNTR110_EL0`/`AMEVTYPER115_EL0` is visually error-prone.
- Study notes: this is primarily a sysreg database test, not an instruction semantics test.
