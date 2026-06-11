# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc64-ctrl-instructions.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-ctrl-instructions.s`
- Purpose: exhaustive MC encoding test for SPARC64 control-flow and conditional-move families. It validates integer branches, annul and prediction modifiers, floating-point branches, register-conditional branches, synthetic return spelling, and conditional integer/FP moves against exact emitted bytes.
- Important symbols/configuration: `! RUN: llvm-mc %s -triple=sparc64-unknown-linux-gnu -show-encoding | FileCheck %s`; label `.BB0`; condition-code domains `%icc`, `%xcc`, `%fcc0..%fcc3`; mnemonics include `b*`, `fb*`, `mov*`, `fmovs*`, `br*`, `movr*`, `fmovr*`, and `return %i7 + 8` checked as `rett`.
- Dependencies: depends on SPARC64 assembler parsing, alias canonicalization in printed assembly, branch-displacement fixup formatting (`A` placeholders), and FileCheck matching of normalized output.
- Integration role: acts as a regression matrix for the Sparc backend’s asm matcher + encoder, especially around modifier folding like `,a`, `,pn`, `,pt`, `%asi`-free branch forms, and alternate spellings like `movre`/`movrz`, `fb`/`fba`.
- Risks: very brittle to printer changes; duplicated expectations intentionally test aliases but make maintenance noisy; broad coverage here can hide missing negative tests for illegal modifier combinations or unsupported `%fcc` values.
- Study notes: read this as a catalog of encoding bitfields by condition-code class. The repeated `0b0100...` / `0b0110...` patterns show how prediction and CC-domain bits move independently from branch condition bits.
