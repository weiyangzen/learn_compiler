# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-persistent-memory.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-persistent-memory.s`
- Purpose: tests persistent-memory cache maintenance instruction `dc cvap`.
- Important symbols/configuration: accepted with `+v8.2a`, `+ccpp`, and `+v8r`; rejected when `ccpp` is absent despite `-v8.2a`.
- Dependencies: feature flag `ccpp` and `dc` system instruction decoder/printer.
- Integration role: validates that the architectural subfeature, not just baseline version, governs mnemonic availability.
- Risks: single-instruction file; failures likely indicate feature wiring issues rather than parser bugs.
- Study notes: diagnostic explicitly names `ccpp`, which is the important dependency to remember.
