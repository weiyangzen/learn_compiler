# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/lit.local.cfg

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/lit.local.cfg`
Local lit config enabling a `diasdk` feature when `config.have_dia_sdk` is true. It integrates DIA-dependent `llvm-pdbutil` tests without globally requiring the SDK. Risk is low; the only study point is feature gating.
