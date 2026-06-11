# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-separator.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-separator.s`
- Purpose: validates AArch64’s multi-character statement separator `%%` in the lexer/parser.
- Important symbols/config: one source line contains `mov x0, x1 %% mov x1, x0`; checks only require that both instructions appear separately with encodings.
- Dependencies: lexer statement-splitting for Darwin ARM64 assembly syntax and normal emission through `llvm-mc`.
- Integration role: catches tokenizer regressions that would merge or truncate adjacent statements on one line.
- Risks: formatting-sensitive; the label check is minimal and does not stress nested/commented separators.
- Study notes: this is a pure parsing test, not an opcode test.
