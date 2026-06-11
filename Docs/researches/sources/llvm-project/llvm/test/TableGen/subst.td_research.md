# Research: sources/llvm-project/llvm/test/TableGen/subst.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/subst.td`
Purpose: positive coverage for `!subst` on strings and records. Important symbols are `Honorific`, `Name`, `AName`, placeholder record `TVAR`, and defs like `JohnSmith`; integration is template-time substitution inside inherited class arguments. Risks/study notes: the file shows string substitution can be nested and that record-valued substitution can replace one record reference (`TVAR`) with another (`Mr`).
