# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/stack-sizes.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/stack-sizes.yaml`
Purpose: validates `.stack_sizes` section emission both as raw `Content` and as structured `Entries` of `<Address, Size>` pairs across 32/64-bit and little/big-endian ELF. Important knobs are `Entries`, optional `Address`, mandatory `Size`, and `Size`/`Content` padding semantics; risk/study point is that `yaml2obj` permits empty or truncated payloads and only enforces schema conflicts, not semantic correctness of the encoded stack-size table.
