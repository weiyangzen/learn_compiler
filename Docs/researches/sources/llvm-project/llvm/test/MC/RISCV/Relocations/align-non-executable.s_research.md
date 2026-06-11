# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-non-executable.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-non-executable.s`
Purpose: verifies label differences across alignment in a non-executable alloc section produce `ADD64/SUB64` relocations when relaxation is enabled. Important symbols are `.L1`, `.L2`, and external `func`; section `.dummy` is alloc-only, not executable. Integration role: protects relocation generation for symbolic subtraction in non-text sections containing instructions. Risk/study note: the distinction between executable/non-executable section flags is the point of the test.
