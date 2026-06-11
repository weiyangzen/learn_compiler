# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-same-section.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-same-section.s`
Same-section VFP literal-load test for `vldr s0`, `vldr d0`, and `vldr.16 s0`, across ARM/Thumb and both endian variants, expecting no relocations. It demonstrates resolved positive and negative PC-relative offsets to `foo`, `bar-8`, `baz`, and `label-8`. This is the positive complement to the diff-section failure case and a good study file for VFP PC-bias differences between ARM and Thumb.
