# Research: sources/llvm-project/llvm/test/MC/AArch64/alias-logicalimm.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/alias-logicalimm.s`
- Purpose: aliasing tests for logical-immediate complement forms like `bic`, `orn`, `eon`, and `bics`.
- Important symbols/configuration: uses `#~2`/`#~3` spellings and verifies canonical printing as `and`/`orr`/`eor` with complemented masks; `+no-neg-immediates` must reject complement syntax.
- Dependencies/integration: immediate parser, alias lowering, and canonical instruction printer.
- Risks/study notes: demonstrates that “negative immediates” feature control also affects bitwise complement syntaxes, not just arithmetic negatives.
