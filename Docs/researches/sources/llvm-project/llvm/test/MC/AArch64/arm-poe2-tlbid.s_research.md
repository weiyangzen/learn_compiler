# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid.s`
- Purpose: positive encode/decode tests for `plbi` spellings that require both `poe2` and `tlbid`.
- Important symbols/configuration: all shown forms take an `x0` register operand even though they decode to generic `sys` instructions when features are absent.
- Dependencies/integration: full MC round-trip testing; missing `tlbid` produces semantic error rather than generic feature-missing text.
- Risks/study notes: useful for distinguishing architectural alias validation from raw system-instruction encoding, since disabled-feature disassembly still prints `sys ...`.
