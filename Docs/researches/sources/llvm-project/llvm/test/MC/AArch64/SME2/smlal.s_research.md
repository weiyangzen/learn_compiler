# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal.s`
- Purpose: broad positive coverage for SME2 `smlal` encodings and canonical disassembly.
- Important symbols/config: standard MC test flow, but objdump uses `--no-print-imm-hex`; checks include scalar-register forms, indexed lane forms, `vgx2`/`vgx4`, and list-vs-list multiply-accumulate forms.
- Dependencies/coverage: requires `+sme2`; visible syntax spans `za.s[wX, a:b]` selectors, explicit and implicit `vgx2/vgx4`, scalar `zN.h`, indexed `zN.h[idx]`, pair/quad lists, wraparound groups, and canonicalization from shorthand range spellings to normalized output.
- Integration role, risks, study notes: this is the main behavioral map for `smlal`; the repetition is intentional to pin down alias handling and every operand family, but it also makes the file expensive to maintain if formatting or parser rules change.
