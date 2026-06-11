# Research: sources/llvm-project/llvm/lib/Target/SPIRV/TargetInfo/SPIRVTargetInfo.h

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/TargetInfo/SPIRVTargetInfo.h`
Purpose: declarations for the SPIR-V target singleton accessors.

Important symbols/configuration: it exposes only `Target &getTheSPIRV32Target()`, `getTheSPIRV64Target()`, and `getTheSPIRVLogicalTarget()`.

Dependencies/integration role: this header is the narrow ABI between the target-info library and backend initialization/registration code.

Risks/study notes: no policy here; it is pure declaration glue.
