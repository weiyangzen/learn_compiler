# Research: sources/llvm-project/llvm/test/MC/ARM/pkhbt-archs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pkhbt-archs.s`
Architecture-availability test for `pkhbt` across several Thumb profiles. The comment explains the architectural matrix: valid from v6T2 upward except v7-M and apparently unavailable on current v8-M handling. Its integration role is feature gating and diagnostic stability for a single but historically awkward instruction.
