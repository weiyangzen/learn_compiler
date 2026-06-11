# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-dit.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-dit.s`
- Purpose: tests Data Independent Timing (`DIT`) pstate/system-register support and immediate validation.
- Important symbols/configuration: under `+v8.4a`, accepts `msr DIT, #1`, `msr DIT, x0`, `mrs x0, DIT`; rejects immediates outside `[0,15]`; without v8.4a, all forms should fail as unknown pstate/sysreg accesses.
- Dependencies: v8.4 sysreg/pstate exposure and pstate immediate validator.
- Integration role: mirrors earlier PAN/UAO tests for a new architectural state bit, ensuring both read/write forms are live only with the correct feature.
- Risks: diagnostic expectations are exact and include both pstate and sysreg failure modes.
- Study notes: DIT is modeled as both an immediate-updatable pstate field and a readable/writable register form.
