# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-cas-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-cas-instructions.s`
Purpose: availability and parsing tests for `cas/casl/casx/casxl/casa/casxa`. V9 accepts them, plain V8 rejects them, and `-mattr=+hasleoncasa` exercises a narrower LEON behavior with immediate ASIs; study note: this file mixes feature gating with ASI parsing/canonicalization, so failures can come from either path.
