# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-shuffle-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shuffle-encoding.s`
Thumb-2 NEON shuffle/permutation test covering `vext`, `vtrn`, `vuzp`, and `vzip` on `d` and `q` registers. The crucial knobs are element-size suffixes and extraction immediates for `vext`. It serves as focused coverage for lane-reordering instructions that share a lot of parser structure but diverge in opcode fields.
