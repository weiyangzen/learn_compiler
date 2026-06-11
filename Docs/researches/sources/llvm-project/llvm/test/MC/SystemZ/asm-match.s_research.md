# Research: sources/llvm-project/llvm/test/MC/SystemZ/asm-match.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/asm-match.s`
- Purpose: debug-only matcher trace test for the SystemZ assembler, ensuring operand debug dumps and match-class reporting are correct under assertions builds.
- Important symbols/configuration: `// REQUIRES: asserts`; `llvm-mc -debug-only=asm-matcher`; checks matcher logs for opcodes like `SLLG`, `LLILL`, `LGR`, `LG`, `STMG`, `MVC`, `MVCK`, `J`, `BRASL`, plus the final pretty-printed assembly.
- Dependencies: LLVM built with assertions/debug logging, SystemZ asm matcher instrumentation, and stable operand pretty-print classes like `MCK_GR64`, `MCK_BDXAddr64Disp20`, `ImmTLS`.
- Integration role: this is not an encoding test; it validates internal matcher diagnostics that help debug tablegen-generated assembler matching behavior.
- Risks: extremely brittle to internal debug text changes; provides no coverage in release builds; failures may reflect logging churn rather than semantic regressions.
- Study notes: useful for understanding how LLVM classifies SystemZ operands internally, especially memory forms and TLS immediates.
