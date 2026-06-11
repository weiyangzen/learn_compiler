# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bfmop4as-widening-diagnostics.s`
- Purpose: negative tests for widening `bfmop4a`/`bfmop4s`.
- Key coverage: destination must be `za[0-3].s`; sources remain half-precision restricted even-register operands or 2-register lists; catches mismatched suffixes and wrong list ranges.
- Dependencies: only `+sme-mop4` is required here.
- Risks/study notes: this file distinguishes widening from non-widening primarily through destination tile shape, which is easy to regress in operand matcher tables.
