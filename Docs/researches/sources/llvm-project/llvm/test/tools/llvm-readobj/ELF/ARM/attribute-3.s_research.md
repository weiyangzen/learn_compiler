# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-3.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-3.s`
- Purpose/integration: ARM EABI mapping coverage for value `3`, especially where “reserved” or deprecated wording matters.
- Key/risk/study: important outputs include `Linux DSO`, `Reserved` for alignment tags, `Tag_FP_arch (deprecated)` for `ABI_HardFP_use`, and combined `TrustZone + Virtualization Extensions`; this catches wording regressions, not just numeric decoding.
