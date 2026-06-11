# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-system-encoding.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-system-encoding.s`
- Purpose: large system-instruction and system-register encoding suite, including barriers, `sys/sysl`, `msr/mrs`, debug registers, generic `S<op0>_<op1>_C...` aliases, v8.3-era registers, and some expected diagnostics.
- Important symbols/config: dual RUN lines compare baseline and `-mattr=+ccidx` output (`CHECK` vs `CHECK-V83`); the file also uses `not llvm-mc` to capture intentional errors such as invalid `c16` and writes to readonly registers.
- Dependencies: AArch64 system-register name tables, feature gating, canonical name printing (`CurrentEL`), barrier immediate/name aliases, generic system-instruction operand parsing, and debug-register encodings.
- Integration role: central regression surface for privileged/system namespace support in the MC layer; also verifies feature-conditional exposure of newer registers like `CCSIDR2_EL1`.
- Risks: very formatting-sensitive and table-driven; changes to canonical capitalization or register aliases can trigger widespread failures; positive coverage dominates, so edge-case diagnostics are selective.
- Study notes: this file is effectively a snapshot of the assembler’s system-register database. The `CHECK-V83` split shows how feature flags expose extra names without changing baseline behavior.
