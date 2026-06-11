# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrInfo.h

Source group: `group-006542-51305c61c7c3`
Grouped report: `Docs/researches/groups/group-006542-51305c61c7c3_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrInfo.h`
- Purpose: declares the `NVPTXInstrInfo` class, the C++ interface for NVPTX machine-instruction semantics.
- Important symbols: constructor `NVPTXInstrInfo(const NVPTXSubtarget&)`, `getRegisterInfo`, and overrides for `copyPhysReg`, branch analysis/editing (`analyzeBranch`, `removeBranch`, `insertBranch`, `reverseBranchCondition`), and commuting support (`findCommutedOpIndices`, `commuteInstructionImpl`). The private helper `invertPredicateBranchInstr` supports the compare-commuting implementation.
- Dependencies: includes `NVPTX.h`, `NVPTXRegisterInfo.h`, `TargetInstrInfo.h`, and generated `NVPTXGenInstrInfo.inc`. It forward-declares `NVPTXSubtarget`.
- Integration role: this header is the C++ side of the TableGen-generated instruction description. `NVPTXGenInstrInfo` supplies opcode metadata; this subclass adds the target-specific procedural behavior generic LLVM passes expect.
- Risks/study notes: the comment block explicitly notes several register-allocation stack-slot helpers are intentionally not implemented because the existing interface does not fit “elementized vector load and store.” That is a useful limitation marker: some generic stack-slot reasoning is deliberately unavailable for NVPTX. The header itself is thin; most behavior is in the `.cpp`.
