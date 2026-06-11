# Research: sources/llvm-project/llvm/test/MC/Mips/virt/set-novirt-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/virt/set-novirt-directive.s`
Negative test that `.set novirt` disables virtualization instructions mid-file even if the target started with `+virt`. It specifically checks `hypcall` is feature-gated after the directive.
