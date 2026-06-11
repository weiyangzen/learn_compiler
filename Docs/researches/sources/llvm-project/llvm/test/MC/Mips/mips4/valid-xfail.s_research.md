# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/valid-xfail.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/valid-xfail.s`
Catalog of paired-single compare instructions that should be valid but still fail, intentionally wrapped in an `XFAIL` harness that expects no encodings. This is not a correctness oracle yet; it is a missing-implementation inventory. Because it only asserts absence of success, it offers little localization when support changes.
