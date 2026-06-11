# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-prfm-slc.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-prfm-slc.s`
Covers new `prfm` mnemonic aliases targeting SLC/ISLC prefetch ops: `pldslckeep`, `pldslcstrm`, `plislckeep`, `plislcstrm`, `pstslckeep`, `pstslcstrm`, plus PC-relative and register-indexed forms. The checks focus on alias naming and operand-form coverage rather than feature errors, so the main risk is printer alias regression for immediate-vs-symbol prefetch operands.
