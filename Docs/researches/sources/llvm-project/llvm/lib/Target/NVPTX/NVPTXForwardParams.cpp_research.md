# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXForwardParams.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXForwardParams.cpp`
- Purpose: machine-function pass that removes unnecessary local-memory parameter moves for device functions when parameters are only read through simple loads.
- Important symbols/configuration: `traverseMoveUse`, `eliminateMove`, `forwardDeviceParams`, `NVPTXForwardParamsPass`. Key opcodes: `MOV32_PARAM`, `MOV64_PARAM`, `LD_*`, `LDV_*`, `cvta_local*`, `cvta_to_local*`.
- Dependencies: `MachineFunctionPass`, `MachineRegisterInfo`, NVPTX opcode namespace.
- Integration role: post-isel cleanup that converts pessimistic “move param to local” lowering into direct `.param` loads by retargeting load operands to the parameter symbol and `DeviceParam` address space.
- Risks: logic is deliberately conservative; any non-load use aborts elimination. It hardcodes operand indices (`LDInstBasePtrOpIdx = 6`, `LDInstAddrSpaceOpIdx = 2`), so instruction format changes would silently break it.
- Study notes: only device-parameter move patterns are optimized; the pass erases both the move and any traversed `cvta_local` conversion chain once all uses are safe.
