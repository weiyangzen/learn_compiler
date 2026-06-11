# Research: sources/llvm-project/llvm/lib/Target/X86/X86TileConfig.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TileConfig.cpp`
Implements the post-register-allocation X86 AMX tile configuration pass. Its job is to materialize actual tile shape bytes into the stack-resident tile config object after physical tile register assignment is known.

Core flow is `tileConfig(MachineFunction&, GetLIs, GetVRM)`: it early-exits unless AMX managed-RA mode is active, finds the `PLDTILECFGV` stack slot, finds the earlier constant write used as an insertion anchor, maps physical `TMM*` registers back to one representative virtual tile register, then emits `MOV8mi/MOV16mi` or `MOV8mr/MOV16mr` stores for tile row/column fields. It updates `LiveIntervals` for inserted instructions and extends live ranges when reading dynamic shape registers.

Dependencies include `VirtRegMap`, `LiveIntervals`, `TileShapeInfo`, `MachineRegisterInfo`, `X86MachineFunctionInfo`, `X86Subtarget`, and register classes (`TILERegClassID`, `TMM0`). Integration role: this pass bridges a pre-RA placeholder (`PLDTILECFGV`) with post-RA concrete AMX config layout required by hardware.

Risks/study notes: the code assumes a single insertion point can be found via `MOV8mi` to the same stack slot and asserts if not; multiple inconsistent immediate defs for a shape also assert. There is a `FIXME` around handling multiple non-identical shape initializations, so unusual SSA/RA patterns could still be under-supported.
