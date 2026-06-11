# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-diff-section.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-diff-section.s`
Negative test showing cross-section relocations for `vldr s0`, `vldr d0`, and `vldr.16 s0` are unsupported in ARM and Thumb for the targeted v8.2a FP16-capable triples. The important configuration is `.arch_extension fp16`, making `vldr.16` legal while still requiring relocation rejection. Integration role is to hold the line on unsupported VFP literal relocation types.
