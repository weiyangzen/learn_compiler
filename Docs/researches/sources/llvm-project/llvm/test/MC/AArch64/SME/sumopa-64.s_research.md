# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-64.s`
Positive test for `sumopa` into `za?.d` using halfword sources. Key configuration is `-mattr=+sme-i16i64`, and legal destinations expand to `za0-za7.d`; otherwise the test structure mirrors the 32-bit file. This distinguishes the extension-specific 16x16->64 accumulation path from baseline SME coverage.
