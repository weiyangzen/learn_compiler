# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpeq-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpeq-diagnostics.s`
Negative test for `cmpeq`, covering restricted predicate range, rejecting merging predication, width mismatches for both same-width and `.d`-rhs forms, immediate range `[-16,15]`, and movprfx unpredictability. Study note: the visible diagnostics define two legal source shapes for the positive file: same-width compare and compare against a `.d` source.
