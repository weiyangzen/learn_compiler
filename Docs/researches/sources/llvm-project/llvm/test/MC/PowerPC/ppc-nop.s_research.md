# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc-nop.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-nop.s`
Object-data test for alignment padding on PPC. After `blr`, `.p2align 3` should insert a canonical PPC nop (`0x60000000`), while alignment after a raw `.byte 0x42` should use zero padding; this guards target-specific nop-filling policy.
