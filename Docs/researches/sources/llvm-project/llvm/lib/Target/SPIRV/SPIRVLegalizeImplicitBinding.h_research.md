# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.h`
- Purpose: declares the new-pass-manager wrapper `SPIRVLegalizeImplicitBinding`.
- Important symbols: `class SPIRVLegalizeImplicitBinding : OptionalPassInfoMixin<...>` with `run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: only depends on `llvm/IR/PassManager.h`; implementation and legacy-pass factory live in the `.cpp`.
- Study note: header is intentionally minimal; all real logic is private to the `.cpp` implementation object.
