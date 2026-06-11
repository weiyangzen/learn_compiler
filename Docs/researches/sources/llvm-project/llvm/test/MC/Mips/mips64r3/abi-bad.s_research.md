# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r3/abi-bad.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/abi-bad.s`
Purpose: same `.set fp=xx` rejection test for `mips64r3`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r3 -target-abi n64`; exact O32-only error.
Dependencies/integration: directive semantics stay enforced across ISA revisions.
Risks: diagnostic text coupling.
Study notes: no r3-specific behavior beyond ensuring consistency.
