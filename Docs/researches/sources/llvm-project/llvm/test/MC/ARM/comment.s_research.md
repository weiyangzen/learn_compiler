# Research: sources/llvm-project/llvm/test/MC/ARM/comment.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/comment.s`
- Purpose: lexer/parser regression ensuring `@` is treated as a comment delimiter in ARM assembly, except where explicitly allowed by `.symver`.
- Important symbols/config: tests branch operands like `boo@plt`, data refs `bar@got`, inline junk after operands, and `.symver definedX, name@...` forms; checks no parser errors and canonical printed output without stray `@` tokens.
- Dependencies/integration: exercises ARM-specific lexer behavior and parser state recovery after `.symver`.
- Risks/study notes: good file for studying target-specific tokenization differences; success criteria are mostly absence of accidental symbol suffix capture.
