# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z.s`
Positive `fcvt` coverage spans three conversion directions: to half, to single, and to double. Important symbols are the `/z` restricted predicates, mixed source widths (`h/s/d`), and `CHECK-UNKNOWN`; one visible risk is the truncated final `CHECK-UNKNOWN` line (`<unknown` missing `>`), which could itself be a test-maintenance issue.
