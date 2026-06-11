# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/stack-sizes.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/stack-sizes.yaml`
Purpose: checks `.stack_sizes` section decoding into `<Address, Size>` pairs, raw fallback for truncation, empty-section behavior, and duplicate-section uniquification. Important fields are `Entries` and raw `Content`; risk is variable-length decoding or partial parse acceptance.
