# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dot-product.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dot-product.s`
Baseline `vmulps` + `vhaddps` + `vhaddps` timing/resource test without bottleneck reporting. It overlaps with `bottleneck-hints-4.s` but here the role is the normal instruction-info/resource-pressure/timeline views for a scalar-reduction pattern.
