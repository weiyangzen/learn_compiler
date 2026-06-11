# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.cpp`
- Purpose: constructs and configures the SPIR-V subtarget, including version/environment selection, extension/ext-inst-set availability, and core GlobalISel components.
- Important symbols: constructor logic for `SPIRVVersion`, `OpenCLVersion`, default `Env`, default extensions by vendor, `addExtensionsToClOpt`, `canUseExtension`, `canUseExtInstSet`, `getPreferredInstructionSet`, `canDirectlyComparePointers`, `setEnv`, `resolveEnvFromModule`, `initAvailableExtensions`, `initAvailableExtInstSets`.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVLegalizerInfo`, `SPIRVRegisterBankInfo`, target machine, command-line options (`translator-compatibility-mode`, `spirv-ext`), and target triple parsing.
- Integration role: central backend configuration object used throughout the passes above. It owns the global registry, call lowering, inline asm lowering, legalizer, register bank info, and instruction selector.
- Risks: environment resolution is stateful and can fatal-error if reset inconsistently. `resolveEnvFromModule` also resets `SPIRVGlobalRegistry` from module data layout, so code holding stale registry assumptions would break.
- Risks: extension availability is filtered through valid-extensions-by-triple, and some behavior changes with vendor defaults or compatibility mode, so backend legality is highly configuration-sensitive.
- Study notes: this file explains how shader vs kernel mode is determined from triple, `hlsl.shader` attributes, or `spirv.MemoryModel` metadata.
