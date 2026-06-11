# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleZvk.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleZvk.td`
Purpose: schedule namespace for vector crypto extensions (`Zvbb`, `Zvbc`, `Zvkb`, `Zvkg`, `Zvkn*`, `Zvks*`, `Zvksh`) and a convenience multiclass to mark the whole family unsupported.

Important symbols/configuration: defines LMUL-aware write/read families for bit operations (`WriteVBREVV`, `WriteVCLZV`, `WriteVCLMULV`), SHA/AES/SM3/SM4/GHASH instructions, and mixed LMUL/SEW-sensitive forms such as `WriteVSHA2MSV`. `UnsupportedSchedZvk` aggregates all per-subextension unsupported multiclasses.

Dependencies: depends on the vector schedule metaprogramming from `RISCVScheduleV.td` and is included by `RISCVSchedule.td`. CPU schedule models can enable selected vector crypto families or blanket-disable them.

Integration role: centralizes vector crypto schedule symbol naming so RVV crypto instructions participate in the same LMUL-aware scheduling system as base vectors.

Risks: as with other generated schedule families, instruction defs must match the generated names exactly. The helper aggregate `UnsupportedSchedZvk` is convenient but coarse; a CPU with partial Zvk coverage must instantiate narrower multiclasses instead.

Study notes: notable detail is reuse of base vector ALU schedules for some ops by comment only (`VANDN uses WriteVIALU[V|X|I]`), which means not every crypto-ish instruction gets a unique schedule family.
