# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-mmx.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-mmx.s`
- Purpose: broad Znver1 regression coverage for legacy MMX state-management, moves, packed arithmetic, logic, compares, multiplies, shifts, unpack, and XOR.
- Important symbols/configuration: starts with `emms`, then mixes register and memory forms for classic MMX instructions; `CHECK` tables reveal heavy use of Zn FPU resources despite MMX’s integer semantics.
- Dependencies/integration role: validates legacy MMX decoding plus the dedicated scheduler mapping used by MCA for pre-SSE vector integer instructions.
- Risks: MMX is legacy and rarely exercised, so this file is valuable for regression safety but likely under-maintained; some instructions share generic models that may not be hardware-precise.
- Study notes: loads/stores are AGU-driven, many packed arithmetic ops map onto FPU pipes, shifts centralize on `ZnFPU2`, and `emms` is marked side-effecting with its own FPU pressure.
