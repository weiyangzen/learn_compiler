# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sxth-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxth-diagnostics.s`
Negative regression for predicated sign-extend-halfword `sxth`, rejecting mismatched widths, missing predicate suffixes, unsupported `.b` and `.h` destinations, and invalid restricted predicates. Study note: the visible legality ladder is narrower than `sxtb`, only permitting `.s` and `.d`.
