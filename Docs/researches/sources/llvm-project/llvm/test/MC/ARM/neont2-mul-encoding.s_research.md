# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-mul-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mul-encoding.s`
Thumb-2 multiply family test for `vmul`, polynomial multiply `vmul.p8`, saturating high multiplies `vqdmulh`/`vqrdmulh`, long multiplies `vmull`, and doubling long multiplies `vqdmull`, including a lane form. It shows how element type, signedness, and result widening alter opcode families. The integration role is classic NEON arithmetic coverage; the lane form is the main high-risk corner.
