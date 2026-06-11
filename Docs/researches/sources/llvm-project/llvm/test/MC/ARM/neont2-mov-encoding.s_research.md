# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-mov-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mov-encoding.s`
Large Thumb-2 NEON move test spanning immediate vector constants (`vmov.i*`, `vmvn.i*`), widen/narrow moves (`vmovl`, `vmovn`, `vqmovn`, `vqmovun`), and scalar lane moves between GPRs and vector lanes. It heavily covers immediate encoding patterns, signed/unsigned saturation variants, and lane load/store syntax. This is a high-value integration file because `vmov` is overloaded across many assembler forms; regression risk is correspondingly high.
