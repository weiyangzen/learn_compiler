# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mubuf.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mubuf.s`
Purpose: broad baseline MUBUF test suite covering loads, stores, formats, atomics, LDS forms, and error handling across SI/CI/VI families. Important symbols/configuration: many prefixes (`SICI`, `VI`, `NOSI`, `NOVI`, `NOSICIVI`, etc.) separate encoding differences and unsupported-feature errors; operands span `offen`, `idxen`, `addr64`, `glc`, `slc`, `tfe`, `lds`, scalar offsets, and `ttmp` registers. Dependencies/integration: this is a central parser/encoder regression file for the MUBUF family and encodes cross-generation opcode renumbering. Risks/study notes: it demonstrates major semantic differences, especially `addr64` only on older generations, VI-only `buffer_store_lds_dword`, float literal atomic operands, and invalid modifier combinations like `tfe` on stores.
