# Research: sources/llvm-project/llvm/test/TableGen/submulticlass-leteq.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/submulticlass-leteq.td`
Purpose: regression test for `let` assignments in sub-multiclasses when comparing negative integers to `bits<8>`. Important symbols are `C`, multiclasses `M0`, `M1`, `M2_0`, `M2_1`, and defs `X0`/`X1`; the distinction is `!eq(Val, !cast<bits<8>>(-1))` versus `!eq(Val, -1)`. Risks/study notes: it demonstrates that explicit casting changes comparison semantics and prevents accidental signed/bitvector conflation.
