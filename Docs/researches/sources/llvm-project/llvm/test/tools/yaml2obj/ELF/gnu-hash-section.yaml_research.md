# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/gnu-hash-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/gnu-hash-section.yaml`
- Purpose: comprehensive `SHT_GNU_HASH` coverage for raw `Content`, structured `Header`/`BloomFilter`/`HashBuckets`/`HashValues`, default `.dynsym` linking, and 32/64-bit layout differences.
- Important rules: the structured keys are all-or-nothing, `Header.SymNdx` and `Shift2` are mandatory, structured mode cannot mix with `Content`/`Size`, `NBuckets`/`MaskWords` can override derived header counts, and empty/no-key sections are legal.
