# Research: sources/llvm-project/llvm/test/Object/BPF/yaml2obj-elf-bpf-rel.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/BPF/yaml2obj-elf-bpf-rel.yaml`
Purpose: builds a synthetic BPF ELF with text, `.stack_sizes`, BSS, and relocation sections to verify both relocation decoding and stack-size reporting. Important symbols/config are `R_BPF_64_64` against global `g`, `R_BPF_64_ABS64` against `.text`, the `.stack_sizes` section linked to `.text`, and a global `test` function symbol; integration is `yaml2obj` to `llvm-readobj -r --stack-sizes`. Risk/study note: this covers nontrivial section/link relationships, so errors in section ordering, symbol indexing, or BPF stack-size metadata handling will show up here.
