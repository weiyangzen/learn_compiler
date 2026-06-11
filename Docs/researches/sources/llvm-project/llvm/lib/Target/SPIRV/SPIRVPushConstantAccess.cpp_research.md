# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.cpp`
- Purpose: rewrites push-constant globals so accesses go through a custom SPIR-V intrinsic and a target extension type, allowing later lowering to proper push-constant layout and `OpAccessChain`.
- Important symbols: `replacePushConstantAccesses`, creation of target ext type `"spirv.PushConstant"`, intrinsic `spv_pushconstant_getpointer`, and registry call `GR->buildAssignPtr`.
- Dependencies: `SPIRVGlobalRegistry`, SPIR-V storage-class/address-space helpers, HLSL cbuffer support headers, LLVM `convertUsersOfConstantsToInstructions`, and SPIR-V intrinsics.
- Integration role: module-level canonicalization before lower phases see push-constant globals. It replaces the original `GlobalVariable` with a new typed global in the same address space and rewrites all uses.
- Risks: users are converted from constant users to instructions up front, so this intentionally mutates IR shape broadly. Correctness depends on later code understanding the `"spirv.PushConstant"` target extension type.
- Study notes: this pass is small but highly specialized; it exists to preserve layout-sensitive information that ordinary pointer typing would lose.
