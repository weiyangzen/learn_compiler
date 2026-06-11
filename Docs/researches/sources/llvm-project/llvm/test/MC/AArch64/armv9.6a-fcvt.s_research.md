# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-fcvt.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-fcvt.s`
Large FEAT_FPRCVT suite for floating-to-integer conversions `fcvtas/au/ms/mu/ns/nu/ps/pu/zs/zu` across `h/s/d` source-destination width combinations. Integration role is broad opcode-table coverage; main risk is opcode-space mix-ups between rounding-mode variants because the forms are highly repetitive.
