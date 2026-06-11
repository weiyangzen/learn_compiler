# Research: sources/llvm-project/llvm/test/tools/llvm-ml/parse_only_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/parse_only_errors.asm`
Purpose: parse-only negative test. Important symbols/configuration: invalid mnemonic `blah` under `/Zs`, with checks that `.text` still does not appear. Dependencies/integration: error reporting in parse-only mode. Risks/study notes: confirms `/Zs` is not “ignore errors”; it only suppresses output generation.
