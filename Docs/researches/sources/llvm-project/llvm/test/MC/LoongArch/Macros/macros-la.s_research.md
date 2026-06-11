# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-la.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-la.s`
Purpose: comprehensive macro expansion test for `la.abs`, `la.pcrel`, `la.got`, and all TLS address forms, including large-symbol variants that need a temporary register. Important details are feature-controlled absolute GOT lowering, `R_LARCH_MARK_LA` on `la.abs`, and TLS relocation families such as `TLS_IE_PC_*`, `TLS_DESC_*`, and `GOT64_PC_*`. Role: this is the main MC regression for LoongArch address-construction macros and their relocation contracts. Risk/study note: it covers many relocation families but only on LA64 and with a fixed register convention.
