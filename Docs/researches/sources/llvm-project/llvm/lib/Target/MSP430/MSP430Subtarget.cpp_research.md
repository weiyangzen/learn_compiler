# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.cpp`
Implements CPU/feature initialization and libcall lowering policy for hardware-multiplier modes. Key points are `initializeSubtargetDependencies`, hidden `-mhwmult` override semantics, construction of `InstrInfo`/`TLInfo`/`FrameLowering`/`TSInfo`, and mapping multiply libcalls to `__mspabi_*` implementations; the main study angle is how features influence runtime library choice more than instruction selection here.
