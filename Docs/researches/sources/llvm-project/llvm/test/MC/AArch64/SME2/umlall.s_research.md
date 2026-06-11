# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall.s

Source group: `group-006724-b9b4b3a92af9`
Grouped report: `Docs/researches/groups/group-006724-b9b4b3a92af9_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall.s`
- Purpose: positive encoding/disassembly coverage for `umlall`, the wider unsigned multiply-accumulate-long family producing `za.s` from byte inputs and `za.d` from halfword inputs.
- Configuration: same multi-stage harness as `umlal.s`, but all positive paths require both `+sme2` and `+sme-i16i64`.
- Important symbols/checks: `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; the file validates exact encodings for scalar vector operands, indexed-lane operands, `vgx2`/`vgx4` grouped lists, and grouped-list-on-both-sides forms.
- Coverage shape: split naturally into `.s` destination tests using `.b` sources and `.d` destination tests using `.h` sources, with alias spellings like `{z0.b-z1.b}` canonicalized in output.
- Dependencies/integration: this is assembler/disassembler ABI-facing coverage for emitted instruction bytes and canonical pretty-printing, not runtime SME behavior.
- Risks: large enumerations can hide missing edge cases because the structure favors representative combinations over rule-oriented minimal cases; maintenance cost is high when syntax normalization changes.
- Study notes: the file is useful as a compact map of accepted operand classes for `umlall`, especially the distinction between plain, indexed, grouped, and dual-grouped forms under SME2 plus `sme-i16i64`.
