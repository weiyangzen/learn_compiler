# Research: sources/llvm-project/llvm/test/TableGen/self-reference-recursion.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/self-reference-recursion.td`
Purpose: negative test for forbidden recursive self-reference through field access. `class A<string self>` defines `x = !cast<A>(self).x`, and `def A0 : A<"A0">;` must error. Risks/study notes: distinguishes legal self-casting patterns from infinite evaluation cycles.
