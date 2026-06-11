# Research: sources/llvm-project/llvm/test/MC/ARM/register-token-source-loc.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/register-token-source-loc.s`
Single diagnostic-location test for `add sp, r0, #4` on `armv6m`, ensuring each alternative parse failure points at the correct token. It specifically checks caret placement for the overall instruction, the first register constraint, the `sp` requirement, and excess operands. This is about UX correctness in diagnostics rather than ISA semantics.
