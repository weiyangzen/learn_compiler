# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt-diagnostics.s`
Negative BF16 test for `bfcvt`, verifying element-width legality, rejection of the `/z` form without newer `sve2p2/sme2p2`, restricted predicate range, and a movprfx hazard when element sizes differ. This documents that the visible file only accepts the predicated merging `z?.h <- z?.s` form in baseline SVE+BF16.
