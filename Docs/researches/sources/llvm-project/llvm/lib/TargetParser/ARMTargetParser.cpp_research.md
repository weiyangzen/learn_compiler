# Research: sources/llvm-project/llvm/lib/TargetParser/ARMTargetParser.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/ARMTargetParser.cpp`
- Implements ARM architecture, FPU, extension, HWDIV, CPU, and ABI parsing, including default CPU/FPU selection, extension-to-feature expansion, and arch-specific ABI rules.
- Important symbols are `parseArch`, `getFPUFeatures`, `appendArchExtFeatures`, `computeDefaultTargetABI`, and `getARMCPUForArch`; risk areas are the many policy tables embedded in switches and `.def` expansions, especially where extension modifiers also mutate selected FPU state.
