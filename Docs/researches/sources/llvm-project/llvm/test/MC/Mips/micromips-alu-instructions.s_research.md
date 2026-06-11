# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-alu-instructions.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-alu-instructions.s`
- Purpose: broad microMIPS ALU encoding test, including aliases/canonicalization and endian differences.
- Key config: dual-endian microMIPS assembly; mixes real instructions and aliases like `move`, `not`, immediate forms, and `addiupc`.
- Important symbols: arithmetic/logical ops, multiply/divide family, `addiupc`, and small-immediate encodings.
- Integration role: baseline encoding regression suite for the microMIPS ALU space.
- Risks/study notes: several source aliases intentionally canonicalize in output (`add` with immediate -> `addi`, `move` -> `or`-family encoding semantics); `addiupc` boundary values are explicitly tested.
