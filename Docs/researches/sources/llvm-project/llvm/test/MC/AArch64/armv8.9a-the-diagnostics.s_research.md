# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the-diagnostics.s`
Pure diagnostics coverage for FEAT_THE pair instructions, systematically rejecting `xzr` in illegal source/destination positions across `rcwswpp*`, `rcwclrp*`, `rcwsetp*`, `rcwsswpp*`, `rcwsclrp*`, and `rcwssetp*`. It complements the positive suite by locking down operand constraints that are easy to regress in table-driven matchers.
