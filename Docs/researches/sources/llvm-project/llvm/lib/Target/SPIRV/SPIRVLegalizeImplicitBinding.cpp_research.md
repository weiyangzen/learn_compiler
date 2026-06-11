# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeImplicitBinding.cpp`
- Purpose: module pass that rewrites `llvm.spv.resource.handlefromimplicitbinding` and `...counterhandlefromimplicitbinding` into explicit binding intrinsics, assigning concrete binding numbers per descriptor set.
- Important symbols: `SPIRVLegalizeImplicitBindingImpl`, `BindingInfoCollector`, `UsedBindings` (`std::vector<BitVector>` indexed by descriptor set), `ImplicitBindingCalls` sorted by `getOrderId`, `verifyUniqueOrderIdPerResource`, and the two replacers `replaceResourceHandleCall` / `replaceCounterHandleCall`.
- Dependencies/integration: operates on LLVM IR `CallInst`s, uses SPIR-V intrinsics from `IntrinsicsSPIRV.h`, exposes both new-PM (`SPIRVLegalizeImplicitBinding::run`) and legacy `ModulePass` entrypoints, and creates replacement declarations via `Intrinsic::getOrInsertDeclaration`.
- Behavior notes: existing explicit bindings are collected first; new bindings are allocated from the first unset bit per descriptor set; calls with the same order ID reuse the same binding number.
- Risks/study notes: validation only checks same-order-ID calls have the same descriptor set, not stronger uniqueness invariants; many arguments are assumed to be `ConstantInt`; `lastOrderId`/`lastBindingNumber` use `uint32_t = -1` sentinel style; counter/resource intrinsic argument layouts differ and are easy to mix up.
