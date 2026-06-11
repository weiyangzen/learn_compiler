# Research: sources/llvm-project/llvm/test/MC/ARM/arm-arithmetic-aliases.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-arithmetic-aliases.s`
- Purpose/config: alias-expansion test for two-operand arithmetic/logical forms and related conditional variants.
- Key coverage/integration/risk: checks that forms like `sub r2, #6` expand to `sub r2, r2, #6`, preserves predicates/condition codes, and includes `add r0, pc, #123` canonicalizing to `adr`; useful for operand-defaulting rules.
