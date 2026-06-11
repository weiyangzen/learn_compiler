# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv.s`
Positive encode/decode coverage for unsigned horizontal add reduction `uaddv` from `z31.{b,h,s,d}` into scalar `d0`. Integration role is reduction-specific MC regression; the exact bytes and simple operand matrix make it easy to spot changes in reduction instruction tables.
