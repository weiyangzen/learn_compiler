# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usvdot-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usvdot-diagnostics.s`
Negative parser test for `usvdot`, focused on the `vgx4` tile form. It validates tile offset range, restricted W-register window, exact 4-register list shape/alignment, required `.s` ZA suffix, invalid grouping (`vgx2` rejected here), and lane bounds `[0,3]`. Integration-wise this freezes the operand contract for a more specialized dot-product variant than `usdot`. Study note: the invalid grouping case shows `usvdot` is intentionally narrower than the more general `usdot`.
