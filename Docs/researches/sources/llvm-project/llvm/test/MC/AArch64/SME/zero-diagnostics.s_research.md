# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/zero-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/zero-diagnostics.s`
Negative/warning test for the SME `zero` tile-list instruction. It checks non-fatal warnings for non-ascending or duplicate tile lists, then hard failures for mismatched size suffixes, missing `}`, excessive list length, invalid tile classes (`za0h.b`, `za15.q`, etc.), and unsupported element widths. Integration role is list-parser and alias validator coverage; study note: this file shows `zero` has richer structural validation than most single-instruction tests.
