# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdrand.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdrand.s`
- Purpose/integration: models `rdrandw/l/q` as very expensive side-effecting instructions with 25 uOps, 7.00 reciprocal throughput, and huge latency (`1386` for word, `100` for dword/qword), plus wide pressure across multiple core ports.
- Risks/study notes: the unusual word-form latency is the standout assertion and likely exists to preserve a backend-specific special case; since these are randomness instructions, this file is about preserving conservative modeling rather than matching ordinary execution heuristics.
