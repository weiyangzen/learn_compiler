# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd-diagnostics.s`
Negative parser test for SVE AES decrypt rounds. It validates vector-list shapes (`x2` vs `x4`, alignment of first vector, matching element types), second-source lane width (`q` only), lane index `[0,3]`, and the requirement that source/destination register lists match.

Integration role: high-value operand-shape coverage for complex list syntax. Study note: the custom error strings around list alignment are useful clues to the underlying operand matcher rules.
