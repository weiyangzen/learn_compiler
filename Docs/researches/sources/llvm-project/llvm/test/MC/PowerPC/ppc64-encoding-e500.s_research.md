# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-e500.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-e500.s`
- Purpose: minimal encoding test for e500/e500mc-specific return-from-exception instructions.
- Important symbols/configuration: checks `rfdi` and `rfmci` under both big-endian and little-endian triples.
- Dependencies: depends on PowerPC MC support for the e500 core instruction subset and FileCheck byte matching.
- Integration role: serves as a narrow regression guard for a core-family-specific opcode area that is separate from the larger Book II/III suites.
- Risks: extremely small scope; it only covers two instructions and one operandless form each, so family-specific regressions elsewhere would not be caught here.
- Study notes: `rfdi` and `rfmci` are useful anchor cases for distinguishing e500-specific privileged return instructions from the Book III `rfi/rfci` family.
