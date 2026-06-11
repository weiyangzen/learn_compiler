# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lor.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lor.s`
- Purpose: verifies ARMv8.1 LOR instructions and registers: load-acquire/store-release variants (`ldlar*`, `stllr*`) plus `LOR*` system registers.
- Important symbols/config: positive encodings under `-mattr=+v8.1a`; negative cases reject wrong base register classes, wrong destination widths, immediate MSR forms, writing readonly `LORID_EL1`, and malformed `mrs`.
- Dependencies: LOR feature gating, system-register tables, exclusive/acquire-release instruction matcher, and diagnostics.
- Integration role: covers a less-common architectural extension that spans both memory ops and privileged register namespace.
- Risks: small matrix compared with main system-register tests; relies on exact error text.
- Study notes: this file complements `arm64-system-encoding.s` by feature-gating a newer register family rather than testing the baseline namespace.
