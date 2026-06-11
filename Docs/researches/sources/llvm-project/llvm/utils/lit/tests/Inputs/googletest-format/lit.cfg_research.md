# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format/lit.cfg`
Minimal suite config selecting `lit.formats.GoogleTest("DummySubDir", "Test")`. It binds the suite name `googletest-format` and tells lit to discover gtest binaries under `DummySubDir` whose names match the `"Test"` suffix rule. Integration role is purely configuration coverage for the GoogleTest format; risk is limited to name/suffix coupling.
