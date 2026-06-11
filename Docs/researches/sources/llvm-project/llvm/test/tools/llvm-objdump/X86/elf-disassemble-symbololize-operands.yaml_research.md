# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbololize-operands.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbololize-operands.yaml`
Purpose: executable ELF fixture for `--symbolize-operands` without BB addr maps, expecting synthetic local labels `<L0>/<L1>` and global variable `<symbol>`. Important sections are `.text` and `.data`, and the test also reruns with `--adjust-vma=0x2000`. Integration role is operand symbolization from raw control flow and symbol tables; risk is typo-prone naming and VMA-adjust interactions.
