# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/MCParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/MCParser/BUILD.gn`
Purpose: builds `LLVMMCParser` for target assembly parsing infrastructure. Key symbols: asm lexer/parser, object-format-specific parsers/extensions, target asm parser base. Dependencies: `MC`, `Support`, `TargetParser`. Integration: base layer under per-target `AsmParser` libraries and tools like `llvm-mc`/`llvm-ml`. Risks/study: distinguish generic parser scaffolding from target matchers generated elsewhere.
