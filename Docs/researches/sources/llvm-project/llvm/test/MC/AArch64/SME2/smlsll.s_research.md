# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll.s`
- Purpose: exhaustive positive regression for `smlsll` encodings, disassembly, and feature gating.
- Key configuration: requires `+sme2,+sme-i16i64`; RUN lines mirror the `smlall` structure with assembly, disassembly, unknown decoding, and byte-stream round-trip.
- Coverage: direct and indexed forms for `za.s` from `.b` inputs and `za.d` from `.h` inputs, plus `vgx2`/`vgx4` vector-list forms and list-to-list forms. Range-list aliases are checked against canonical printed forms.
- Dependencies/integration: stresses the AArch64 SME2 encoder/decoder tables and feature plumbing across `llvm-mc` and `llvm-objdump`.
- Risks/study notes: like `smlall.s`, this is dense and repetitive, so maintenance errors are a real risk. The file is strong for valid encodings but relies on the separate diagnostics file for invalid cases.
