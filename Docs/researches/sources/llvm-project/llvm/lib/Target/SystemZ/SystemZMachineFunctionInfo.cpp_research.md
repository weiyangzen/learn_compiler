# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.cpp

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineFunctionInfo.cpp`
Purpose: Out-of-line definitions for `SystemZMachineFunctionInfo`, mainly to anchor the vtable and support cloning into a new `MachineFunction`.

Important symbols/configuration:
- `anchor()` pins the vtable to this TU.
- `clone(...)` delegates to `DestMF.cloneInfo<SystemZMachineFunctionInfo>(*this)`.

Dependencies/integration role:
- Works with LLVM’s `MachineFunctionInfo` cloning infrastructure, used by MIR duplication/transforms.

Risks:
- Minimal implementation, but cloning is shallow-by-member-copy through `cloneInfo`; future pointer-owning fields in `SystemZMachineFunctionInfo` would need extra care.

Study notes:
- The interesting semantics are in the header; this file is mostly linkage/plumbing.
