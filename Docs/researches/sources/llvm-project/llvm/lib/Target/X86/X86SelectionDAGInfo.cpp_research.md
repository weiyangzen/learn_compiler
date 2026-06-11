# Research: sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.cpp

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.cpp`
Purpose: X86-specific `SelectionDAGTargetInfo` implementation, mainly for custom node naming/verification and custom lowering of `memset`/`memcpy` to `REP STOS`/`REP MOVS`.

Important symbols/configuration: hidden flag `x86-use-fsrm-for-memcpy` can force FSRM-based `REP MOVSB` lowering when the subtarget supports it. `getTargetNodeName` and `isTargetMemoryOpcode` manually cover X86ISD nodes not generated from `.td` files. `verifyTargetNode` whitelists a handful of known shape mismatches before delegating to generic verification. The lowering helpers are:
- `getOptimalRepType`: picks `i8/i16/i32/i64` from alignment and mode.
- `emitRepstos` / `emitRepmovs`: materialize copies to `AX/CX/DI` or `CX/DI/SI` and create `X86ISD::REP_STOS` / `X86ISD::REP_MOVS`.
- `emitConstantSizeRepstos` / `emitConstantSizeRepmov`: choose inline REP lowering or bail out to generic lowering based on size, alignment, `hasMinSize`, ERMSB/FSRM, and tail-byte leftovers.

Dependencies/integration: uses `X86Subtarget`, `X86RegisterInfo`, `MachineFrameInfo`, `SelectionDAG`, `TargetLowering`, and generated `X86GenSDNodeInfo`. These hooks are called during SelectionDAG lowering of memory intrinsics.

Risks: custom lowering is intentionally conservative. Non-constant sizes generally fall back, except the FSRM fast path. Segment-relative address spaces (`>= 256`), reserved `EDI` on 32-bit targets, or possible base-register conflicts all disable REP-based lowering. The fallback logic is correct-looking but easy to miss when studying performance changes because many cases silently return empty `SDValue()`.

Study notes: the key decision points are alignment, inline-size threshold, and subtarget features (`hasERMSB`, `hasFSRM`). The code also shows how SelectionDAG chains/glue are used to model physical-register setup for REP instructions.
