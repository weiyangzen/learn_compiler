# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.cpp

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.cpp`
Purpose: implementation of the analysis helpers used to reason about current/required `VL`/`VTYPE` state for `RISCVInsertVSETVLI` and related passes.

Important symbols/configuration:
- Utility accessors: `getVLOp`, `getSEWOp`, `getVecPolicyOp`, `getTWidenOp`, `getVNInfoFromReg`.
- Semantic helpers:
  - `getEEWForLoadStore`, `isMaskRegOp`, `hasUndefinedPassthru`, `isLMUL1OrSmaller`.
  - `areCompatibleVTYPEs`: compares two encoded vtypes under a `DemandedFields` mask.
  - `getDemanded`: derives which VL/VTYPE subfields an instruction actually cares about.
- `RISCVVSETVLIInfoAnalysis` methods:
  - `forwardVSETVLIAVL`: canonicalizes AVL by forwarding through defining `vsetvli` when VLMAX matches.
  - `getInfoForVSETVLI`: extracts exact state transition from explicit vector-config instructions.
  - `computeInfoForInstr`: infers the required `VSETVLIInfo` for a normal RVV instruction, including policy, AVLs, VLMAX sentinel conversion, scalar insert/extract peculiarities, `TWiden`, alt format, and load/store EEW assertions.

Dependencies:
- Uses `LiveIntervals`/`VNInfo` to tie AVL register operands to specific reaching defs when available.
- Driven by `RISCVInstrInfo`/`RISCVII` TSFlags and `RISCVVType` encoding/decoding rules.
- Sensitive to subtarget features such as fixed VLEN knowledge and FP64 vector support.

Integration role:
- Supplies the semantic comparison layer that lets `RISCVInsertVSETVLI` reuse or merge vector configuration state safely.
- Encodes “what part of VL/VTYPE matters” rather than just “what operands were present.”

Risks:
- Semantics around tail/mask agnostic vs undefined passthru are subtle; comments explicitly distinguish architectural agnostic from compiler-undefined.
- Correctness depends on TSFlags and opcode classification staying aligned with lowering.
- Some choices are intentionally approximated for state tracking, e.g. scalar extracts with invented AVL.

Study notes:
- `getDemanded` is the conceptual center: it defines when two vector states are interchangeable for a given MI.
- The AVL-forwarding optimization is small but important for collapsing chains of dependent `vsetvli` results.
