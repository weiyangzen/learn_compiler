# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2-xfail.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2-xfail.s`
XFAIL sentinel for a known bug: `rdhwr $sp,$11` is supposed to be invalid on `-mcpu=mips32` but currently assembles, so the test is deliberately structured to XPASS when rejection starts happening. Its only visible dependency is `not llvm-mc | not FileCheck` plus `# CHECK-NOT: error`; study note: this is status-tracking infrastructure, not coverage of correct current behavior.
