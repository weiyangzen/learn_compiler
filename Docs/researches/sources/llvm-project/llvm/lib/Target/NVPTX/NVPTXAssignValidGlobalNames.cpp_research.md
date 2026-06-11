# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAssignValidGlobalNames.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAssignValidGlobalNames.cpp`
- Purpose: module pass that sanitizes names of certain globals/functions so illegal PTX identifier characters never reach MC/`ptxas`.
- Important symbols/configuration: `NVPTXAssignValidGlobalNames`, `runOnModule`, `createNVPTXAssignValidGlobalNamesPass`, use of `NVPTX::getValidPTXIdentifier`.
- Dependencies: LLVM `ModulePass`, `Function`, `GlobalVariable`, and NVPTX utility naming helper.
- Integration role: early cleanup pass protecting downstream assembly emission from backend/assembler naming mismatches.
- Risks: only renames local-linkage functions and globals, plus externally linked shared globals; externally linked non-shared symbols are intentionally left untouched, so illegal names there must be handled elsewhere.
- Study notes: the pass always returns `true`; renaming may trigger LLVM’s automatic collision suffixing, so stable output names are not guaranteed if sanitized names collide.
