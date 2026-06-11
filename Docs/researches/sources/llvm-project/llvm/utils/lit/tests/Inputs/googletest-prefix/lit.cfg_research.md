# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/lit.cfg`
Uses `lit.formats.GoogleTest("DummySubDir", test_suffix="", test_prefix="test_")` and names the suite `googletest-format`. Important configuration is that discovery is driven entirely by `test_prefix`. Integration role is coverage for prefix-based file matching in the gtest format.
