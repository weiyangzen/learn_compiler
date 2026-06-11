# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-disassemble-symbolize-operands.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-bbaddrmap-disassemble-symbolize-operands.yaml`
Purpose: large executable ELF fixture for `--symbolize-operands` with `SHT_LLVM_BB_ADDR_MAP`, including separate-text-section and shared-map variants. Important structures are `.llvm_bb_addr_map.*` sections with BB IDs/metadata/ranges, symbols `foo`, `foo.cold`, `bar`, `symbol`, and both ATT/Intel expected `<BB*>` labels. Integration role is basic-block label synthesis from addr maps; risk is YAML complexity and sensitivity to map semantics.
