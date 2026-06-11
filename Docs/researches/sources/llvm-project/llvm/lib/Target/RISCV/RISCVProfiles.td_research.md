# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVProfiles.td

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVProfiles.td`
- Purpose/integration: TableGen definitions for named RISC-V ISA profiles and their feature bundles.
- Key symbols/config: reusable feature lists (`RVI20U32Features`, `RVA23S64Features`, `RVB23U64Features`, `RVM23U32Features`), `RISCVProfile`, `RISCVExperimentalProfile`, and exported profile features like `RVA22U64`, `RVB23S64`, `experimental-rvm23u32`.
- Core logic/deps: profiles are modeled as `SubtargetFeature`s that flip `Is<NAME>` booleans and carry an aggregate list of required extensions.
- Risks/study notes: profile definitions are purely compositional, so drift between these lists and processor defs would create confusing user-visible ISA strings. The `Experimental` bit is the only visible status marker in this file.
