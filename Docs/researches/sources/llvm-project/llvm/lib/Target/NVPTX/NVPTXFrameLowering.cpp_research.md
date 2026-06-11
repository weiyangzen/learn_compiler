# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXFrameLowering.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXFrameLowering.cpp`
- Purpose: implements stack/frame lowering for NVPTX’s local-memory “depot” model rather than a conventional call stack.
- Important symbols/configuration: constructor chooses `StackGrowsUp`, `hasFPImpl` always true, `emitPrologue`, `getFrameIndexReference`, `eliminateCallFramePseudoInstr`, `getDwarfFrameBase`.
- Dependencies: `NVPTXRegisterInfo`, `NVPTXSubtarget`, `NVPTXTargetMachine`, machine frame/instr builders.
- Integration role: creates `%SP`/`%SPL` setup from the synthetic local depot object when stack objects exist, and maps frame indices relative to `NVPTX::VRDepot`.
- Risks: prologue asserts no shrink-wrapping support; frame setup is emitted only if stack objects exist and only if the relevant frame registers are used.
- Study notes: the prologue emits `MOV_DEPOT_ADDR[_64]` plus `cvta.local[_64]`; epilogue is empty because storage is modeled as a function-local PTX object rather than dynamically adjusted stack state.
