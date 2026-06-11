# Research: sources/llvm-project/llvm/test/MC/Mips/virt/set-virt-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/virt/set-virt-directive.s`
Positive counterpart showing `.set virt` enables virtualization instructions on CPUs that support the ASE but did not start with it enabled. The visible encoding check for `hypcall` confirms this is a real feature toggle, not just syntax acceptance.
