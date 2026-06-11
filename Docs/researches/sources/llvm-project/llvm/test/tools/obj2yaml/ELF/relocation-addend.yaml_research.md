# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-addend.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-addend.yaml`
Purpose: checks that relocation addends are emitted as signed decimal values across 64-bit and 32-bit ELF, including min/max bounds, and omitted when zero. Important symbols are `.rela.text`/`.rela.text` plus `Addend`; risk is sign-extension or formatting mistakes when converting stored addends to YAML.
