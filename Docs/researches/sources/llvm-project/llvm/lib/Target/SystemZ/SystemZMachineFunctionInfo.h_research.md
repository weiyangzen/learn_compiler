# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.h

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.h`
Purpose: Per-function target-specific state for SystemZ codegen, covering ABI frame details, varargs bookkeeping, TLS local-dynamic access counting, and z/OS XPLINK-specific metadata.

Important symbols/configuration:
- `SystemZ::GPRRegs`: compact description of a saved/restored GPR range plus stack offset.
- `SystemZMachineFunctionInfo` fields:
  - `SizeOfFnParams`: caller parameter area size.
  - `SpillGPRRegs` / `RestoreGPRRegs`: callee-save GPR ranges.
  - `VarArgsFirstGPR` / `VarArgsFirstFPR`, `VarArgsFrameIndex`, `RegSaveFrameIndex`.
  - `FramePointerSaveIndex`.
  - `NumLocalDynamics`: count of local-dynamic TLS accesses.
  - `VRegADA`: incoming z/OS XPLINK ADA virtual register.
- Exposes simple getters/setters plus `incNumLocalDynamicTLSAccesses()` and `clone()`.

Dependencies/integration role:
- Used across frame lowering, varargs lowering, TLS cleanup, and z/OS ABI support.
- `NumLocalDynamics` directly feeds `SystemZLDCleanup` early-exit logic.

Risks:
- This is a shared mutable state bag; pass ordering matters because consumers assume producers already initialized relevant fields.
- `unsigned`/`int` mix for frame indices is historical but easy to misuse.
- The TLS access counter is monotonic only; if earlier transformations remove accesses without updating it, cleanup just becomes less precise, not incorrect.

Study notes:
- Good map of backend concerns not naturally expressible in generic LLVM `MachineFunction`.
- The comments are ABI-centric and indicate which later passes likely read each field.
