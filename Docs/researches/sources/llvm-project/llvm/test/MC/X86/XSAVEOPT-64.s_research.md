# Research: sources/llvm-project/llvm/test/MC/X86/XSAVEOPT-64.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVEOPT-64.s`
- Purpose: 64-bit encoding checks for `xsaveopt` and `xsaveopt64`.
- Important symbols/configuration: plain vs REX.W alias spellings and standard `%rdx/%rax` addressing coverage.
- Integration role: ensures 64-bit parser and encoder agree on XSAVEOPT aliases.
- Risks/study notes: no feature enablement or error-path tests.
