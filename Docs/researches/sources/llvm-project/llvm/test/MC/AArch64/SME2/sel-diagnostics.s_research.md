# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sel-diagnostics.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sel-diagnostics.s`
- Purpose: negative parser diagnostics for SME2 `sel`.
- Important symbols/config: single `RUN:` uses `not llvm-mc ... -mattr=+sme2` and checks exact error text with `FileCheck`.
- Dependencies/coverage: validates malformed vector lists, wrong vector counts, alignment rules on starting register for 2- and 4-vector lists, and suffix mismatches between operand lists.
- Integration role, risks, study notes: this locks down user-facing diagnostics such as “invalid number of vectors” and the stricter “expected list with 4/2 consecutive SVE vectors...”; risk is high message-string brittleness, but it documents parser constraints clearly.
