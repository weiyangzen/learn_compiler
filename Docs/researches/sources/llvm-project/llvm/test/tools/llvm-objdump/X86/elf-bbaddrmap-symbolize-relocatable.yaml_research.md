# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-symbolize-relocatable.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-symbolize-relocatable.yaml`
Purpose: relocatable-object counterpart to BB addr map symbolization, plus a second malformed doc that lacks a relocation section and should warn. Important parts are `.llvm_bb_addr_map`, `.rela.llvm_bb_addr_map`, symbol/value pairs `a`, `c`, `h`, `h1`, and the warning text. Integration role is relocation-assisted address resolution for addr maps in ET_REL files; risk is relocation/index bookkeeping.
