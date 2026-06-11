# Research: sources/llvm-project/llvm/lib/Target/Sparc/LeonFeatures.td

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonFeatures.td`
- Purpose: TableGen feature flags for LEON-specific ISA extensions and errata workarounds.
- Important symbols/configuration: `UMACSMACSupport`, `LeonCASA`, `InsertNOPLoad`, `DetectRoundChange`, `FixAllFDIVSQRT`, `LeonCycleCounter`, `FixTN0009` through `FixTN0013`.
- Dependencies/integration: included by `Sparc.td`; generates subtarget feature bits consumed by `SparcSubtarget`, delay-slot filler, and LEON passes.
- Risks/study notes: features are encoded as boolean target-feature toggles with target-facing option names; many later passes assume these bits imply specific hardware hazards and should stay synchronized with processor definitions.
