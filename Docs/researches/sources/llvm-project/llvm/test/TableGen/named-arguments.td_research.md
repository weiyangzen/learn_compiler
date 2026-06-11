# Research: sources/llvm-project/llvm/test/TableGen/named-arguments.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/named-arguments.td`
Purpose: exercises named template arguments for classes, multiclasses, and anonymous subroutine-style class instantiations. Key symbols are `TestClass`, `TestMultiClass`, `TestSubroutine`, plus eight success cases and eight error cases for unknown names, invalid identifiers, positional-after-named ordering, `?` values, and duplicate bindings; integration is argument parsing and template substitution. Risks/study notes: this file proves named arguments preserve defaults and order independence while still enforcing single-assignment and early type/name validation.
