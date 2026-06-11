# Research: sources/llvm-project/llvm/test/MC/ARM/arm-ldrd.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-ldrd.s`
- Purpose/config: negative diagnostics for invalid `ldrd` register combinations and base/destination aliasing under `+v5te`.
- Key coverage/integration/risk: systematically checks “Rt must be even-numbered”, sequential pair requirements, `Rt` not being `r14`, and base register conflicts across multiple addressing forms; good study file for operand-constraint enforcement.
