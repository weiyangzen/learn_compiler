# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/MIRParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/MIRParser/BUILD.gn`
Purpose: defines `LLVMMIRParser` for parsing MIR test/input files. Key symbols: lexer, parser, and top-level MIR parser sources. Dependencies: `AsmParser`, `BinaryFormat`, `CodeGen`, `IR`, `MC`, `Support`, `Target`. Integration: used by tools/tests needing machine IR round-tripping, especially `llc` and MIR-based tests. Risks/study: boundary between textual MIR and live CodeGen structures is the key area to inspect.
