# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/sve-instructions.s

Source group: `group-007033-7e44125f940c`
Grouped report: `Docs/researches/groups/group-007033-7e44125f940c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/sve-instructions.s`
- Purpose: large AArch64 SVE instruction corpus used as assembler input for `llvm-mca` tests. It is data-only: a dense list of valid instruction spellings and operand forms, not an executable program.
- Important symbols/configuration: no labels, directives, or `RUN` lines. Coverage spans many SVE families: arithmetic, predicates, FP/crypto, reductions, gathers/scatters, prefetches, `mrs/msr` for `ZCR_*`, and vector-length-sensitive ops like `cnt*`, `inc*`, `dec*`, `rdvl`, `while*`, `ptrue`, `ld/st*`, `prf*`.
- Dependencies: relies on LLVM’s AArch64 assembler/parser understanding SVE syntax, operand constraints, immediates, predication modes (`p?/m`, `p?/z`), scalable addressing (`mul vl`), and system-register names.
- Integration role: shared input fixture under `Inputs/`; other `llvm-mca` tests can include or pipe this file to validate parsing and instruction-table coverage across a broad SVE surface.
- Risks: highly maintenance-heavy and easy to drift from the backend as encodings, aliases, or scheduling support change; broad coverage but no inline assertions here, so failures depend on external harnesses; the file’s size makes omissions/duplicates hard to spot manually.
- Study notes: treat it as an opcode/operand coverage map. The useful patterns are the repeated edge values (`z0`/`z31`, `p0`/`p7`/`p15`, min/max immediates, signed/unsigned indexed addressing, lane forms like `z7.h[7]`) because those are the real parser/MC stress cases.
