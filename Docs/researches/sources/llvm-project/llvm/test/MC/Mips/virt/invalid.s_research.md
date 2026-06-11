# Research: sources/llvm-project/llvm/test/MC/Mips/virt/invalid.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/virt/invalid.s`
Negative parser/validator test for MIPS virtualization ASE instructions on 32-bit and microMIPS targets with `+virt`. It exhaustively checks operand count/type/range errors for `mfgc0/mtgc0/mfhgc0/mthgc0`, `hypcall`, and TLB guest ops like `tlbginv`; this file is effectively the operand contract for the VZ instruction set.
