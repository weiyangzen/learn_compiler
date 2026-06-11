# Research: sources/llvm-project/llvm/test/MC/Sparc/sparcv8-instructions.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv8-instructions.s`
- Purpose: small SPARCv8 encoding check for floating-point compare instructions and their exception-signaling variants.
- Important symbols/configuration: `-triple=sparc`; checks `fcmps/fcmpd/fcmpq` and `fcmpes/fcmped/fcmpeq` with exact encodings.
- Dependencies: `llvm-mc` SPARC v8 instruction definitions and the printer used by `-show-encoding`.
- Integration role: verifies baseline FP compare opcode selection before v9-specific extensions complicate the instruction space.
- Risks: narrow coverage only covers one operand pattern and no diagnostics; regressions in register parsing or alternate spellings would not be caught.
- Study notes: useful as a minimal example of how scalar width and exception behavior are encoded in the low opcode bits.
