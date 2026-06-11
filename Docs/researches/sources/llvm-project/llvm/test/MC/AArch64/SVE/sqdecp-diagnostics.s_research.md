# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp-diagnostics.s`
Negative test for `sqdecp`; it validates scalar/vector destination classes, optional `w` partner rules, and strict predicate operand qualification (`pN.b/h/s/d`, not bare `p0`, not `/z`, not `.q`). It also checks the usual predicated-`movprfx` unpredictability for the vector form.
