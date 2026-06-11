# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/abi-bad.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/abi-bad.s`
Purpose: same O32-only directive rejection for `.set fp=xx` on `mips64r5`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r5 -target-abi n64`.
Dependencies/integration: directive validator consistency.
Risks: exact message coupling.
Study notes: purely policy coverage.
