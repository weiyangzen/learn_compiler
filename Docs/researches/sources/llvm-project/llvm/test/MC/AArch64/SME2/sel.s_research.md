# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sel.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sel.s`
- Purpose: positive encoding/disassembly coverage for SME2 `sel`.
- Important symbols/config: standard MC test pipeline with encoding checks, feature-missing rejection, objdump round-trip, and unknown decoding when SME2 is disabled.
- Dependencies/coverage: requires `+sme2`; covers 2-vector and 4-vector list forms across `.h`, `.s`, `.d`, and `.b`, with predicate operands `pn8`, `pn11`, `pn13`, `pn15`.
- Integration role, risks, study notes: this is the acceptance surface for `sel` syntax and canonical pretty-printing; study it to see the operand shape `dest-list, pn, src-list, src-list` and the distinction between pair lists `{z0, z1}` and ranged quad lists `{z0 - z3}`.
