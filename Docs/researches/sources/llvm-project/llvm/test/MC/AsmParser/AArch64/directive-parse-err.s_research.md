# Research: sources/llvm-project/llvm/test/MC/AsmParser/AArch64/directive-parse-err.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/AArch64/directive-parse-err.s`
Large negative parser suite for AArch64 that ensures many directives reject trailing `$` separators but accept end-of-line comments. Important dependency is the exact diagnostic count (`59`) and per-directive column accuracy; integration role is statement-termination/error-recovery testing in the generic asm parser.
