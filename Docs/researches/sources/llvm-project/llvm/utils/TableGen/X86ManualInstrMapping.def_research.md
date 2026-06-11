# Research: sources/llvm-project/llvm/utils/TableGen/X86ManualInstrMapping.def

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86ManualInstrMapping.def`
Purpose: macro-driven override/exclusion file for X86 instruction remapping, especially EVEX compression, ND conversion, and SSE2AVX pairing. Important symbols/config: `NOCOMP`, `ENTRY`, `NOCOMP_ND`, `ENTRY_ND`, and `ENTRY_SSE2AVX`; consumers are `X86InstrMappingEmitter` passes that build different tables from the same data file. Integration/risk/study notes: this file captures irregular encoding relationships and explicit “do not compress” cases that automatic structural matching cannot infer safely, so mapping regressions are often data fixes here rather than algorithm changes.
