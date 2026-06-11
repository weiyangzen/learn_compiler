# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterClasses.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterClasses.td`
- Purpose: TableGen helper layer that factors common patterns for PowerPC register classes and register operands.
- Key symbols: `PPCRegisterClass`, `PPCNonAllocatableRegisterClass`, `PPCRegisterClassWithSize`, `PPCRegisterClassWithPriority`, `PPCGPRRegisterClass`, `PPCRegOperandOnly`, `PPCRegOperand`.
- Important configuration: `PPCGPRRegisterClass` embeds ABI-dependent alternative allocation orders via `AltOrders` and `AltOrderSelect` calling `PPCSubtarget::getGPRAllocationOrderIdx()`.
- Dependencies: Generic TableGen `RegisterClass`, `RegisterOperand`, `AsmOperandClass`, and string metaprogramming operators like `!cast`, `!strconcat`, `!tolower`.
- Integration role: Shared building blocks used heavily by `PPCRegisterInfo.td`, `...MMA.td`, and `...DMR.td`; it keeps register/operand declarations uniform.
- Risks/study notes: Operand naming and parser class naming conventions are coupled; `PPCRegOperandOnly` assumes `PPCReg<RCName>AsmOperand` exists.
