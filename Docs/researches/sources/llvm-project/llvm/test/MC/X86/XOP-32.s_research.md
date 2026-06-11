# Research: sources/llvm-project/llvm/test/MC/X86/XOP-32.s

Source group: `group-006959-c34b5b555179`
Grouped report: `Docs/researches/groups/group-006959-c34b5b555179_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XOP-32.s`
- Purpose: assembler encoding regression test for 32-bit X86 XOP-family instructions, plus related vector encodings appearing in the same coverage set, under `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important configuration: `RUN:` forces 32-bit mode; `CHECK:` lines assert exact bytes for each form. The file systematically varies memory addressing (`disp32`, `(%edx)`, `64(%edx,%eax)`, indexed large positive/negative displacements), register width (`%xmm` vs `%ymm` where applicable), and operand ordering.
- Important visible instruction families:
  - Fraction/rounding-like vector ops: `vfrczpd`, `vfrczps`, `vfrczsd`, `vfrczss`.
  - Multi-source/select/compare: `vpcmov`, `vpcomlt*`.
  - Permute-with-immediate: `vpermil2pd`, `vpermil2ps`.
  - Horizontal add/sub groups: `vphadd*`, `vphsub*`.
  - Multiply-accumulate families: `vpmacs*`, `vpmacss*`, `vpmadcs*`, `vpmadcss*`.
  - Rotate/shift families with immediate and variable forms: `vprot*`, `vpsha*`, `vpshl*`.
- Dependencies: LLVM X86 MC encoder/printer, FileCheck, AT&T syntax operand parser, 32-bit ModRM/SIB/disp encoders, and XOP/VEX prefix emission logic.
- Integration role: this is broad encoder coverage for uncommon vector instructions that are easy to regress because they mix legacy 32-bit addressing with modern multi-operand encodings, immediate bytes, and operand-order-sensitive syntax.
- Risks: coverage is wide but shallow on semantics; rare ISA features can drift if backend tables change; operand-order mistakes are a real hazard because many tests differ only by register/memory position and one trailing immediate/control byte.
- Study notes: read it as a matrix. Within one mnemonic family, LLVM is checking prefix selection, opcode byte, ModRM/SIB/disp encoding, lane width differences, and whether AT&T operand order maps to the right encoded register fields. The repeated large `485498096` / `-485498096` displacements are there to force full disp32 encoding and signed handling.
