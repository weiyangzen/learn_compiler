# Research: sources/llvm-project/llvm/test/MC/X86/apx/add-att.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/add-att.s`
- Purpose: very broad ATT-syntax APX `add` suite, including the `{nf}` no-flags decorator.
- Important symbols/configuration: `{evex}`, `{nf}`, three-operand APX forms, register/memory/immediate permutations across all widths, plus i386 rejection with `ERROR-COUNT-104`.
- Integration role: major regression surface for APX syntax, EVEX encoding, and the extra no-flags encoding bit.
- Risks/study notes: huge and byte-sensitive; the negative error-count check is fragile, and the file verifies encoding only, not flag behavior.
