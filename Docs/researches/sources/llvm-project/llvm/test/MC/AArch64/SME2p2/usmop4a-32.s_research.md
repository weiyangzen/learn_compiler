# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-32.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4a-32.s`
Positive MC coverage for `usmop4a` into `za?.s` from byte sources under `+sme-mop4`; `RUN` lines verify assembly, object disassembly, missing-feature rejection, and re-encoding fidelity. The sample matrix spans all four source-shape combinations and both low/high register banks, so it doubles as compact documentation of operand packing for this mixed-sign family.
