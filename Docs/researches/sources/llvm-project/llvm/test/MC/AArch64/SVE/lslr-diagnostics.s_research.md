# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lslr-diagnostics.s`
Purpose: diagnostic checks for `lslr`, the predicated register right-shift-with-left semantics form. It only validates restricted predicate range and element-width matching against a `.d` shift-count source. Risk/study note: coverage is intentionally narrow because `lslr` has fewer accepted syntactic families than `lsl`.
