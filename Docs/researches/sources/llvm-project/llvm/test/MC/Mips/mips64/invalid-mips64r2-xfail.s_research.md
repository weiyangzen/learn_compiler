# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2-xfail.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2-xfail.s`
Purpose: tracks a known bug where `rdhwr` should be rejected for `-mcpu=mips4` on a MIPS64 triple but currently is not.
Important symbols/configuration: `XFAIL: *`; `not llvm-mc` plus `not FileCheck`, with `CHECK-NOT: error`.
Dependencies/integration: sentinel for future behavior change in feature gating.
Risks: intentionally inverted logic is easy to misread; once fixed it will XPASS and require cleanup.
Study notes: treat this as debt documentation, not specification.
