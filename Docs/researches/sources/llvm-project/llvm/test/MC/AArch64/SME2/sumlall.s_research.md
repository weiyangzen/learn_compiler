# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sumlall.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sumlall.s`
- Purpose: exhaustive MC test for `sumlall` SME2 encodings and disassembly across scalar-indexed and grouped-vector forms.
- Important symbols/config: `RUN` lines exercise assembly, disassembly, round-trip through raw encodings, feature gating with `-mattr=+sme2`, and fallback `<unknown>` output when disassembling with `-mattr=-sme2`. `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` are the main assertions.
- Visible instruction space: tests plain indexed forms like `za.s[w8, 0:3], z0.b, z0.b[0]`, grouped `vgx2` and `vgx4` source lists, optional omission of explicit `vgx2`/`vgx4` in source syntax, wrapped register ranges such as `{z31.b - z2.b}`, and lane-indexed grouped forms.
- Dependencies/integration: depends on LLVM AArch64 SME2 assembler/parser, encoder/decoder, objdump pretty-printer, and canonical printer behavior for vector list normalization.
- Risks: large hand-written matrix is good for regression detection but brittle to formatting/canonical spelling changes; it mostly proves positive cases and feature gating, not malformed operands.
- Study notes: useful as a map of operand-class boundaries for `sumlall`: ZA tile slice selection, source element width `.b`, grouped list cardinality, canonical expansion of wrapped ranges, and implicit normalization of omitted `vgxN`.
