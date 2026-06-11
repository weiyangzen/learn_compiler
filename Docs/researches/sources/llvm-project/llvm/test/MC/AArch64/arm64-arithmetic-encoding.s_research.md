# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-arithmetic-encoding.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-arithmetic-encoding.s`
- Purpose: focused encoding test for core scalar arithmetic instructions and related aliases on AArch64.
- Important symbols/configuration: `RUN` invokes `llvm-mc -triple arm64-apple-darwin -mattr=neon -show-encoding`; `foo:` covers add/sub with carry, immediate and shifted-register forms, extend forms, divide, variable shifts, one-operand bit ops, multiply-add/high, move-immediate, conditional compare/select, and scalar saturating narrow.
- Dependencies/integration role: validates opcode emission, shift/extend encoding fields, SP/WSP special cases, condition-code handling, and alias printing (`cmp`, `cmn`, `mov`).
- Risks: some checks mix raw encoding-only assertions with mnemonic assertions, so failures may be harder to localize; SP/WSP and extend cases are frequent sources of parser/printer mismatches.
- Study notes: a compact map of major scalar arithmetic encoding families. The extend-form blocks are the best quick reference for how W-register sources interact with X-register destinations.
