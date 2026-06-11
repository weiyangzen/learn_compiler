# Research: sources/llvm-project/llvm/test/TableGen/subst2.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/subst2.td`
Purpose: regression test for non-recursive substitution behavior. `Text` performs `!subst("NORECURSE","foo", text)` and then `!subst("RECURSE","RECURSE", ...)`, yielding `RECURSE foo` rather than repeated expansion. Risks/study notes: documents that `!subst` is direct replacement, not a recursive rewrite system.
