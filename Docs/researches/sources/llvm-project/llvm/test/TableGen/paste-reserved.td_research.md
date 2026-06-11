# Research: sources/llvm-project/llvm/test/TableGen/paste-reserved.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/paste-reserved.td`
Purpose: checks that token pasting with reserved words fails cleanly. Key symbols are `list1`, `list_paste`, and `name_paste#in`; integration is `#` token concatenation and parser keyword handling. Risks/study notes: protects against accidental creation of reserved identifiers via paste, both in values and record names.
