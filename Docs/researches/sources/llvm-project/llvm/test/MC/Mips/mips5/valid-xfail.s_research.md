# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/valid-xfail.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/valid-xfail.s`
Large XFAIL inventory for MIPS5 instructions that ought to be accepted but currently are not, mostly the paired-single/PS family plus related conversions and moves. It uses a “no encoding” pattern rather than a real golden output, so it is a roadmap of missing MC support more than a correctness test. The downside is low precision when any subset starts working.
