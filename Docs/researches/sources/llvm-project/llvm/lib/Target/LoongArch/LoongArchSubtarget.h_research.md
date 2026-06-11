# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.h`
Purpose: declares the LoongArch subtarget object and exposes target feature/state queries to the backend.
Important symbols/configuration: stores generated feature booleans, `GRLen`, `GRLenVT`, ABI, frame lowering, instr info, target lowering, DAG info, alignment knobs, and `MaxInterleaveFactor`.
Dependencies: frame lowering, ISel lowering, instr/register info, base info, target machine.
Integration role: the main shared configuration object returned per function by the target machine; nearly every backend component queries it for feature predicates and policy.
Risks: `is64Bit()` is defined as `HasLA64`, so feature consistency established in the `.cpp` is essential. Some defaults are explicitly provisional.
Study notes: read this with `LoongArchGenSubtargetInfo.inc` in mind; many feature getters are generated, while target-specific policy getters are hand-written here.
