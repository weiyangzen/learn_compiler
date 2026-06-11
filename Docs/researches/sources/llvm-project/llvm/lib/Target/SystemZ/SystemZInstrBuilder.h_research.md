# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrBuilder.h

Source group: `group-006591-55e6b15a8ca9`
Grouped report: `Docs/researches/groups/group-006591-55e6b15a8ca9_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrBuilder.h`
Purpose: provides a tiny SystemZ-specific `BuildMI` helper, `addFrameReference`, for attaching a frame-indexed BDX memory operand plus matching `MachineMemOperand`.

Important symbols/configuration: `addFrameReference(const MachineInstrBuilder&, int FI)` inspects the built instruction’s `MCInstrDesc`, derives `MOLoad`/`MOStore` flags from `mayLoad()` and `mayStore()`, creates fixed-stack pointer info via `MachinePointerInfo::getFixedStack`, and appends operands in SystemZ memory-reference order: frame index, immediate offset, base/index register `0`, and the MMO. `Offset` is initialized to `0` and passed through unchanged.

Dependencies: uses `MachineFrameInfo`, `MachineInstrBuilder`, and `MachineMemOperand`, plus the instruction descriptor and parent `MachineFunction` context reached through the partially built `MachineInstr`.

Integration role: this is a convenience layer for backend code that emits frame accesses and wants the correct SystemZ operand shape and memory metadata without repeating boilerplate. It matters for later alias analysis, scheduling, and frame-index elimination.

Risks: the helper assumes the target instruction expects this exact BDX operand layout and that stack references start with zero displacement here. Memory flags are inferred only from `mayLoad`/`mayStore`, so any finer-grained semantics must come from elsewhere. Because it is `static inline` in a header, misuse propagates widely and silently.

Study notes: inspect call sites to see which opcodes use this helper and how frame indices are later rewritten. Compare its operand sequence against SystemZ addressing forms in the TableGen files.
