# Research: sources/llvm-project/llvm/test/MC/AArch64/optional-hash.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/optional-hash.s`
Purpose: regression test for optional `#` parsing in immediates (`PR18929`) across scalar, FP, and vector compare syntax.
Important symbols/configuration: assembles to object then disassembles with `llvm-objdump --no-print-imm-hex`; examples omit `#` in `cmp`, `fmov`, `fcmp`, `cmgt`, `fcmeq`.
Dependencies/integration: exercises printer/parser round-trip normalization, where disassembly reintroduces canonical `#`/immediate formatting.
Risks/study notes: focused on accepted syntactic sugar, not encoding edge cases.
