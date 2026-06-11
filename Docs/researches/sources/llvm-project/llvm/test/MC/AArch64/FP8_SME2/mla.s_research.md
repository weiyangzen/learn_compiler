# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla.s`
Positive MC regression for FP8 SME2 `fmlal` and `fmlall` encodings, covering scalar, indexed-lane, `vgx2`, and `vgx4` tuple forms with both explicit and implicit `vgx` syntax. Key configuration is `-mattr=+sme-f8f16,+sme-f8f32`; checks validate canonical printed operands, exact byte encodings, feature-gated failures, `<unknown>` disassembly when features are disabled, and encode/disassemble round trips. Integration-wise this guards assembler, disassembler, and operand canonicalization; the main risk is brittleness to pretty-print changes or operand alias rewrites, especially around tuple ranges and omitted `vgx2`.
