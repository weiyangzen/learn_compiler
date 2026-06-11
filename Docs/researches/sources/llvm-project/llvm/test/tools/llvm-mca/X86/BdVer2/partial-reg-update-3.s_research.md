# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-3.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-3.s`
Purpose: three 16-bit ops on `%dx` demonstrate ILP loss from a false dependency, called out explicitly in the comment. The important checks are the 1.00 IPC, 3.0 block throughput, and monotonically growing wait times across `addw`, `movw`, and `xorw`. Integration role is minimal partial-register chain regression; risk is that any future partial-register renaming improvement would invalidate the serialized timeline.
