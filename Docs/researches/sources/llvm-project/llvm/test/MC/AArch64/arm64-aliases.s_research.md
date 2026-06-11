# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-aliases.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-aliases.s`
- Purpose: validates assembler/disassembler alias rules for scalar and vector AArch64 instructions, especially cases where canonical output differs from input mnemonic.
- Important symbols/configuration: `RUN` uses `-mattr=neon -output-asm-variant=1 -show-encoding -print-imm-hex`; `foo:` groups cases such as `mov` from `add/orrr`, `tst/cmn/cmp`, `neg/negs`, `mvn`, bitfield aliases, shift aliases, extend aliases, multiply aliases, conditional-select aliases, system op aliases, and AdvSIMD comparison/shift aliases.
- Dependencies/integration role: couples parser and pretty-printer behavior to alias tables in AArch64 MC; also checks system-instruction mnemonic expansion (`ic`, `dc`, `at`, `tlbi`) and verbose AdvSIMD syntax lowering.
- Risks: these tests lock down printer preference, not just correctness, so benign canonicalization changes will fail; some cases intentionally prefer one overlapping encoding family (`MOVZ/MOVN` vs `ORR`) and are easy to regress when immediate-selection heuristics change.
- Study notes: good reference for “which spelling wins” in LLVM. The SYS/TLBI block is especially useful for operand-count and Rt=31 alias behavior.
