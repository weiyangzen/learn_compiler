# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-parrsing.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-parrsing.td`
Purpose: parse-stage introspection for builtin patterns. It stops after parsing and checks the internal dump for a `GIReplaceReg` apply root and a `GIEraseRoot` apply pattern. Role: documents the combiner parser’s IR model for builtins, including operand tables. Study note: despite the filename typo, the content is about parse structure, not runtime emission.
