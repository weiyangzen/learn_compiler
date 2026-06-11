# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMTInstrFormats.td

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMTInstrFormats.td`
- Purpose: TableGen encoding-format definitions for the MIPS MT instruction subset.
- Important symbols/configuration:
  - Base class `MipsMTInst` sets decoder namespace and standard-encoding predicate.
  - Small helper wrapper classes `OPCODE1` and `FIELD5` define named bit constants.
  - Concrete format classes:
    - `COP0_MFMC0_MT` for COP0 MFMC0-style ops with `Op1`, `Op2`, and `sc`
    - `COP0_MFTTR_MT` for thread register moves with `rt`, `rd`, `u`, `h`, `sel`
    - `SPECIAL3_MT_FORK`
    - `SPECIAL3_MT_YIELD`
- Dependencies/integration:
  - Extends generic `MipsInst`; intended for use by MT instruction definition files elsewhere.
- Integration role:
  - Provides reusable raw encodings for MT instructions, especially COP0 and SPECIAL3 forms.
- Risks:
  - Encoding-only file; correctness depends on downstream instruction definitions choosing the right `FIELD5`/`OPCODE1` constants.
  - Comment on `SPECIAL3_MT_YIELD` says `// FORK`, suggesting a likely stale comment near a similar encoding form.
- Study notes:
  - Much smaller and more mechanical than the MSA files; this subset is focused on opcode field layout rather than semantic patterning.
