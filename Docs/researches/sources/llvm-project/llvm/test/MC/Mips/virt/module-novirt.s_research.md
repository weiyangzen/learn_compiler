# Research: sources/llvm-project/llvm/test/MC/Mips/virt/module-novirt.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/virt/module-novirt.s`
Checks `.module novirt` clears the VZ ASE flag in emitted `MIPS.abiflags` even when the command line enabled `+virt`. It is an object-metadata test: the source body is trivial, but the real dependency is ABI-flags emission.
