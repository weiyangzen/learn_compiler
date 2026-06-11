# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvtn-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvtn-diagnostics.s`
Negative coverage for `uqcvtn`, centered on bad list cardinality/alignment and invalid source suffixes. `FileCheck` locks both generic errors like “invalid number of vectors” and the more specific aligned-consecutive-list diagnostic. Its integration role is to keep the vector-list parser and operand matcher consistent for the `uqcvtn` narrowing form. Study note: unlike `uqcvt`, this mnemonic only accepts the 4-register narrowing families shown here.
