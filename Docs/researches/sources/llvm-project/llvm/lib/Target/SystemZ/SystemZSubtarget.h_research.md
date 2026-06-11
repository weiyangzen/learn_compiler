# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.h

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.h`
Purpose: Declares the SystemZ subtarget object, its feature bits, and the backend services hung off it.

Important symbols/configuration: The class stores `TargetTriple`, `SpecialRegisters`, `InstrInfo`, `TLInfo`, `TSInfo`, and `FrameLowering`. Generated feature booleans are materialized through `GET_SUBTARGETINFO_MACRO`. Public hooks expose instruction info, register info, target lowering, SelectionDAG info, frame lowering, and policy toggles: machine scheduler enabled, alias analysis enabled, early if-conversion enabled, optional subreg liveness, XRay support enabled. ABI helpers include `isTargetELF`, `isTargetGOFF`, `isTargetXPLINK64`, `isTargetzOS`, plus `isAddressedViaADA` and `isPC32DBLSymbol`.

Dependencies/integration: Central subtarget declaration included across the SystemZ backend. It ties generated subtarget metadata to concrete backend components.

Risks: Because this class owns many backend policy decisions, any new feature bit or ABI mode usually requires corresponding accessor and normalization work here and in the `.cpp`. The template accessors for special registers/frame lowering assume correct dynamic type selection elsewhere.

Study notes: This header is the hub for backend configuration. When tracing “why did the backend choose X,” this class is often where feature/ABI policy becomes visible to the rest of the target.
