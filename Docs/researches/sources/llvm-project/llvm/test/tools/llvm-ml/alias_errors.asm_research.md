# Research: sources/llvm-project/llvm/test/tools/llvm-ml/alias_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/alias_errors.asm`
Purpose: negative parser test for malformed `alias` directives. Important symbols/configuration: invalid missing angle brackets, wrong separators, and unterminated bracket forms; checks specific parser diagnostics like `expected <aliasName>` and `unexpected token in alias directive`. Dependencies/integration: exercises front-end directive parsing only. Risks/study notes: diagnostic wording/position is part of the contract here, so parser refactors must preserve messages or update tests.
