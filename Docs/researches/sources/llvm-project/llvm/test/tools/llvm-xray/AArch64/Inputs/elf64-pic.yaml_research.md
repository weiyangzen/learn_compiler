# Research: sources/llvm-project/llvm/test/tools/llvm-xray/AArch64/Inputs/elf64-pic.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/AArch64/Inputs/elf64-pic.yaml`
Purpose: PIC ELF fixture for XRay on AArch64. Important sections are `.rela.dyn`, `xray_instr_map`, and `xray_fn_idx`; important symbols are `_Z3foov`, `_Z3barv`, and `_Z3jarv`, with relocations binding instrumentation entries to `.text` in a shared-object layout. Dependencies are ELF relocation handling and XRay section parsing. Integration role is binary-input coverage for PIC/shared-library instrumentation maps; risk is that relocation/table offsets are opaque and tightly coupled.
