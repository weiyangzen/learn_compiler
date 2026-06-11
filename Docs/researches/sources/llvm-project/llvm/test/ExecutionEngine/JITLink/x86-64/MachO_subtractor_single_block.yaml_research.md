# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_subtractor_single_block.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_subtractor_single_block.yaml`
Purpose: synthetic Mach-O object proving `X86_64_RELOC_SUBTRACTOR` works even when fixup and target reside in the same block, here within `__eh_frame`. The YAML also includes `__compact_unwind` and named symbols `EH_Frame1`, `func.eh`, `_main`. Integration role: exercises a tricky subtractor-within-single-block case that can arise in unwind sections. Risk: highly coupled to handcrafted Mach-O/YAML structure.
