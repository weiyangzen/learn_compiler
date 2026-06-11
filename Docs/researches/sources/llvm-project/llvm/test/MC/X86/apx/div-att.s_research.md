# Research: sources/llvm-project/llvm/test/MC/X86/apx/div-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/div-att.s`
- Purpose: Covers APX EVEX and `{nf}` forms of unsigned `div` in AT&T syntax over byte/word/dword/qword register and memory operands.
- Important details: Only unary divisor operands are present, matching ISA semantics; the test mostly proves EVEX prefix acceptance and correct ModRM encoding, while rejecting i386. Integration role is APX flag-control support on existing divide instructions; risk is limited but high impact because divide encodings are old and easy to break with APX prefix plumbing.
