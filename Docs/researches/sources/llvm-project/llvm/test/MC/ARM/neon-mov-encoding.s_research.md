# Research: sources/llvm-project/llvm/test/MC/ARM/neon-mov-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-mov-encoding.s`
Purpose: verifies a large slice of NEON move-family encodings: immediate lane fills (`vmov.i*`), inverted immediates (`vmvn.i*`), widen/narrow moves (`vmovl`, `vmovn`, `vqmovn`, `vqmovun`), scalar lane transfers between ARM core registers and NEON lanes, and unary `vmvn` alias collapse. Important symbols/config: `RUN` uses Cortex-A8 ARM triple with `-show-encoding`; checks include canonicalization of immediates, lane indices, and type suffix erasure for the register-register `vmvn` family, which always prints as plain `vmvn`. Dependencies/integration: exercises parser rules for immediate encoding classes, lane addressing syntax like `d16[1]`, and alias lowering into specific VFP/NEON encodings. Risks/study notes: this is a dense alias test and therefore good for parser regressions; negative coverage is absent, so illegal immediates/lane widths are not validated here.
