# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/symbol-visibility.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/symbol-visibility.yaml`
Purpose: checks symbol visibility decoding through the `Other` field for `STV_DEFAULT`, `INTERNAL`, `HIDDEN`, and `PROTECTED`. Important note: `default` visibility is effectively omitted while non-default visibilities are emitted, so this is also a default-elision test.
