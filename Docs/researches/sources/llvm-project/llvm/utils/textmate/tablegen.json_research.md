# Research: sources/llvm-project/llvm/utils/textmate/tablegen.json

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/textmate/tablegen.json`
- Purpose: TextMate grammar for TableGen syntax highlighting.
- Key symbols/config: top-level `patterns` include comments, preprocessor, strings, integers, builtin types, keywords, classes, defs, and values; the `repository` defines named regex groups like `bang_operators`, `record_body`, and `types`.
- Dependencies / risks / study notes: pure editor grammar, not compiler logic; regex scopes are expressive but fragile, especially around recursive `values` and preprocessor handling; useful study point is which TableGen constructs the LLVM editors consider semantically distinct.
