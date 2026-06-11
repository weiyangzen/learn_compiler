# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_subtractor_single_block.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_subtractor_single_block.yaml`
Purpose: synthetic Mach-O ensuring `ARM64_RELOC_SUBTRACTOR` works when fixup and target reside in the same block, notably inside `__eh_frame`. Important configuration is the explicit relocation table across `__text`, exception tables, `__eh_frame`, and `__compact_unwind`; integration is a no-error JITLink load. Risk: YAML is dense, but it isolates a subtle block-local subtraction case.
