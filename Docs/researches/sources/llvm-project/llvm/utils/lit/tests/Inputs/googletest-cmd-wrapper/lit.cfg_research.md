# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-cmd-wrapper/lit.cfg

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-cmd-wrapper/lit.cfg`
Configures a `GoogleTest` suite whose test command is wrapped by `sys.executable`; on Windows/cygwin it adjusts the suffix expectation. Purpose: verify `GoogleTest.prepareCmd()` and `run_under` handling.
