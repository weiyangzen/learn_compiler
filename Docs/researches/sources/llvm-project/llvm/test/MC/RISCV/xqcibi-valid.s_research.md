# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibi-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibi-valid.s`
Positive encoding/disassembly coverage for all major `Xqcibi` and `qc.e.*` branch-immediate opcodes. It checks printed assembly, object disassembly, raw encodings, and alias/compression behavior where short `qc.e.*` forms should print as non-extended `beqi`/`bnei`/etc. under `-M no-aliases`. Dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`; integration role is end-to-end MC encode/decode regression coverage. Risk: encoding bytes and alias expectations can both change if matcher priority changes; study note: the final block documents when extended encodings collapse into compressed/non-extended spellings.
