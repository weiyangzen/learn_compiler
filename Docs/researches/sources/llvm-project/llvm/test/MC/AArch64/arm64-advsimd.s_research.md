# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-advsimd.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-advsimd.s`
- Purpose: exhaustive MC assembler/disassembler encoding test for AArch64 AdvSIMD/NEON syntax, including arithmetic, reductions, lane moves, aliases, FP16 vector ops, widening/narrowing, modified immediates, indexed forms, shifts, table lookups, crypto-adjacent polynomial multiply, and verbose syntax variants.
- Important symbols/configuration: single `foo:` anchor; `RUN` uses `llvm-mc -triple arm64-apple-darwin -mattr=crypto,fullfp16 -output-asm-variant=1 -show-encoding | FileCheck`. Coverage depends on `crypto` and `fullfp16` being enabled.
- Dependencies/integration role: exercises AArch64 MC parser, printer, alias canonicalization, feature gating, and encoder bit layouts. Heavy use of `CHECK` lines makes this a regression net for opcode tables and pretty-print normalization.
- Risks: very broad file means small backend changes can break many checks; alias-heavy regions (`dup`/`mov`/`ins`/`umov`, verbose syntax) are sensitive to printer canonicalization rather than encoding bugs; duplicated patterns can hide missing corner cases outside covered lane/immediate combinations.
- Study notes: useful as a catalog of canonical printed forms and feature-sensitive encodings. Pay attention to sections testing alias collapse (`mov` vs `ins`/`umov`), half-precision vector ops, and shift/narrow families because they encode many operand-shape rules.
