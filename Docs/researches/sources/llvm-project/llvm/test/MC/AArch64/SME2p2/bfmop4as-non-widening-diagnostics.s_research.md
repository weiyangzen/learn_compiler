# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening `bfmop4a`/`bfmop4s`.
- Key coverage: validates ZA tile kind (`za[0-3].h` only here), restricted even-register domains for source vectors, and 2-vector list shape/range for both left and right operands.
- Dependencies: assembled with `+sme-mop4,+sme-b16b16`.
- Risks/study notes: many cases differ only by register class/range, so this file documents operand-class rules more than instruction semantics.
