# Research: sources/llvm-project/llvm/test/TableGen/self-reference.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/self-reference.td`
Purpose: broad positive suite for legal self-reference forms in defs, classes, multiclasses, and anonymous records. Important symbols are classes `A` through `G`, records like `A0`, `B0`, `C0`, `E0`, `F0`, and anonymous records generated in `foreach` and `defm`; integration is late resolution of self names and type establishment. Risks/study notes: this is the main guide to where self-reference is intentionally supported, especially via `!cast<type>("SelfName")` during superclass construction.
