# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/elf-disassemble-symbolize-operands.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/AMDGPU/elf-disassemble-symbolize-operands.yaml`
- Purpose: Dual YAML ELF fixtures for AMDGPU disassembly with `--symbolize-operands`, one relocatable (`ET_REL`, zero section addresses) and one shared (`ET_DYN`, nonzero section addresses). The check ensures objdump invents branch labels `L0/L1/L2` consistently and anchors them correctly even when there are no local symbols left.
- Dependencies/integration/risk/study notes: Important visible state is the lone global symbol `break_cond_is_arg`, `.text` contents, and section addresses differing between variants. This is a good study file for symbolization heuristics that derive labels from control flow rather than symbol tables.
