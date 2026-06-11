# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-diagnostics.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-diagnostics.s`
- Purpose: targeted diagnostics for Armv8.3-A additions, mainly pointer-auth load instructions and ID register access.
- Important symbols/configuration: rejects `msr ID_ISAR6_EL1, x0`; validates `ldraa/ldrab` index range/multiplicity and flags writeback-base-equals-destination as unpredictable.
- Dependencies: writable/readable sysreg classification, PA load addressing-mode validator, special unpredictable-instruction checks.
- Integration role: ensures assembler emits architecture-specific diagnostics beyond generic parse errors.
- Risks: index diagnostics depend on exact wording and numeric bounds; unpredictable checks are subtle semantic rules.
- Study notes: `ldraa/ldrab` offsets must be multiples of 8 in `[-4096, 4088]`; `sp`/`xzr` combinations show additional operand restrictions.
