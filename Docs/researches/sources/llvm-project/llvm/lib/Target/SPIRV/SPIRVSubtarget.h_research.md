# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.h`
- Purpose: declares the SPIR-V subtarget API and owned backend components.
- Important symbols: environment enum `Kernel/Shader/Unknown`, version/accessor methods, extension/ext-inst-set queries, `resolveEnvFromModule`, `getSPIRVGlobalRegistry`, and GlobalISel component accessors (`getCallLowering`, `getRegBankInfo`, `getLegalizerInfo`, `getInstructionSelector`, `getInlineAsmLowering`).
- Dependencies: many SPIR-V backend headers (`CallLowering`, `FrameLowering`, `ISelLowering`, `InlineAsmLowering`, `InstrInfo`) plus LLVM target/subtarget headers.
- Integration role: defines the cross-cutting services consumed by nearly every file in this subset, especially passes that need registry, environment, or extension knowledge.
- Risks: `getBound()` delegates to the registry; callers rely on the registry being initialized/reset appropriately. `MaxLegalAddressSpace = 6` is a hardcoded backend limit worth tracking for address-space-sensitive work.
- Study notes: the header makes clear that SPIR-V backend typing is split between normal LLVM types and registry-managed SPIR-V types/extensions, which is a recurring theme across these files.
