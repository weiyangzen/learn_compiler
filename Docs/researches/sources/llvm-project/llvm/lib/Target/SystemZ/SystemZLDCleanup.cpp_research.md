# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLDCleanup.cpp

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZLDCleanup.cpp`
Purpose: MachineFunction pass that deduplicates local-dynamic TLS base fetches so repeated `TLS_LDCALL` sequences in a function reuse one computed module TLS base per dominator path.

Important symbols/configuration:
- `SystemZLDCleanup : MachineFunctionPass`.
- Requires `MachineDominatorTreeWrapperPass` and preserves CFG.
- Uses `SystemZMachineFunctionInfo::getNumLocalDynamicTLSAccesses()` as a cheap early-exit filter.
- Core methods:
  - `VisitNode`: dominator-tree preorder walk, carrying current cached TLS base virtual register.
  - `SetRegister`: after first `TLS_LDCALL`, copies `R2D` into a new virtual `GR64BitRegClass` register.
  - `ReplaceTLSCall`: replaces later `TLS_LDCALL` with `COPY` back into `R2D`.

Dependencies/integration role:
- Assumes `TLS_LDCALL` returns the TLS base in physical register `R2D`.
- Relies on Machine IR dominance rather than dataflow analysis, which is enough for path-local reuse.
- Coupled to `SystemZMachineFunctionInfo` bookkeeping done earlier in lowering/isel.

Risks:
- Correctness depends on no intervening semantic change to what `R2D` means for `TLS_LDCALL`.
- Only preorder dominance propagation is modeled; if future TLS sequences require more context than “last dominating base value,” this pass becomes insufficient.
- The pass rewrites instructions in-place while iterating; current code is careful, but changes to iterator behavior would be sensitive.

Study notes:
- This is a targeted MIR cleanup, not a generic CSE pass.
- The design is minimal: first dominating call materializes a vreg snapshot; later calls become copies into the ABI-required physical result register.
