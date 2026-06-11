# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ElimAvailExtern.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ElimAvailExtern.cpp`
- Purpose: removes or privatizes `available_externally` definitions after they have served optimization/import purposes.
- Important symbols/configuration: flags `-avail-extern-to-local` and `-avail-extern-gv-in-addrspace-to-local`; helpers `deleteFunction`, `getNewName`, and overloads of `convertToLocalCopy`; statistics for removals/conversions.
- Dependencies/integration: uses `CtxProfAnalysis` to prefer localization over deletion in specialized contextual-profiling modules; uses `getUniqueModuleId()` for collision-resistant renaming.
- Risks/study notes: function localization only rewrites direct-call uses to the local clone and leaves non-call uses pointing at a declaration of the original name, preserving identity-sensitive behavior. Global-variable privatization is explicitly described as generally unsafe outside special cases, and normal elimination drops initializers/bodies then converts linkage to external.
