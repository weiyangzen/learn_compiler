# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-expr.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-expr.s`
Purpose: regression that Intel-expression parsing reports a clean error at end-of-statement. Important symbols/config: minimal label plus dangling `i-` expression. Integration role: isolates `ParseIntelExpr` EOF handling rather than instruction logic; risk/study note: tiny parser-only guard.
