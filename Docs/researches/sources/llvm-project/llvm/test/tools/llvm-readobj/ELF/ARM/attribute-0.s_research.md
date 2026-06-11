# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-0.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-0.s`
- Purpose/integration: broad ARM EABI attribute decode table for zero-valued tags, checking both assembler round-trip text and `llvm-readobj --arch-specific` descriptions.
- Key/risk/study: it exercises many tags (`Tag_CPU_arch`, `Tag_FP_arch`, `Tag_ABI_*`, `Tag_compatibility`, `Tag_Virtualization_use`) all at value `0`; main risk is mapping-table drift, and the file is a reference point for default/“not permitted” semantics.
