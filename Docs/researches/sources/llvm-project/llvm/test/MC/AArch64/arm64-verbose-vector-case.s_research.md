# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-verbose-vector-case.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-verbose-vector-case.s`
- Purpose: checks that verbose vector element suffixes are case-insensitive for `pmull`/`pmull2`.
- Important symbols/config: uses lower-case and upper-case `h/b/q/d` suffix spellings under `-mattr=crypto`; both forms must print back canonically in lower-case with identical encodings.
- Dependencies: crypto extension gating, vector-type parser, and case normalization in the printer.
- Integration role: parser usability regression for one crypto instruction family.
- Risks: tiny scope; does not generalize case-insensitivity across all vector instructions.
- Study notes: the duplicated check blocks are intentional: same opcodes, different input case.
