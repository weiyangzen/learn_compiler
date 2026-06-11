# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.h

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.h`
Purpose: declaration of the SPIR-V `TargetMachine` subclass. It owns the `SPIRVSubtarget`, the object-file lowering object, and exposes the target-specific TTI and pass configuration hooks.

Important symbols/configuration: `usesPhysRegsForValues()` is hardcoded `false`, matching the pipeline’s no-register-allocation design. `getSubtargetImpl()` always returns the single stored `Subtarget`, both globally and per-function, and `registerPassBuilderCallbacks()` is the new-pass-manager integration point.

Dependencies/integration role: this header sits between LLVM’s generic `CodeGenTargetMachineImpl` and SPIR-V-specific lowering/TTI/subtarget code. Other backend code uses it to query subtarget features, build pass configs, and obtain the `TargetLoweringObjectFile`.

Risks/study notes: the design is intentionally simple, but it means per-function subtarget variation is not modeled here beyond reusing the same stored `SPIRVSubtarget`. When tracing target decisions, this class is mostly a hub rather than a policy-heavy component.
