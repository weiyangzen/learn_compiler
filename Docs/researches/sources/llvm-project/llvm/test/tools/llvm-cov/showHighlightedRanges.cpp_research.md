# Research: sources/llvm-project/llvm/test/tools/llvm-cov/showHighlightedRanges.cpp

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/showHighlightedRanges.cpp`
- Purpose/role: Verifies highlighted uncovered/interesting ranges emitted by `llvm-cov show -dump` in both text and HTML modes.
- Key content: Uses dead code after `return`, untaken branches, zero-trip loops, and split ternaries to force highlight spans; shared checks assert line/column starts.
- Risks/study notes: High coupling to source layout and spacing. Strong reference for how `llvm-cov` chooses highlight spans on multi-line expressions and structurally dead code.
