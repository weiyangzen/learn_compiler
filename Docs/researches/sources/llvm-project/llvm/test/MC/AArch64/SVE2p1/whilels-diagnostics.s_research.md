# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels-diagnostics.s`
Negative coverage for `whilels`, structurally matching the other diagnostics files. It is mainly about parser contracts: accepted PN range, required suffixes, valid vector-list pairing, and operand-count/pattern errors; exact messages make it useful but fragile if diagnostics are rephrased.
