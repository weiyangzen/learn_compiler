# Research: sources/llvm-project/llvm/test/MC/MachO/zerofill-sect-align.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/zerofill-sect-align.s`
Purpose: verifies the zerofill section itself is aligned to satisfy its strongest member. Important symbols/configuration: `_a` size `1` align `0`, `_b` size `4` align `4`, yet `_a` lands at `0x10` because the whole `__bss` is first raised to the stronger alignment. Integration role: protects section-level alignment propagation; risk is aligning only individual symbols and not the section base.
