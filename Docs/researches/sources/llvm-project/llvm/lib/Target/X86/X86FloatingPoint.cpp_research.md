# Research: sources/llvm-project/llvm/lib/Target/X86/X86FloatingPoint.cpp

Source group: `group-006616-897a2145dc10`
Grouped report: `Docs/researches/groups/group-006616-897a2145dc10_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FloatingPoint.cpp`
Purpose: converts pseudo x87 register-file operations (`FP0`-`FP6`) into concrete x87 stack-register instructions, while maintaining exact stack state across CFG edges using edge bundles instead of splitting critical edges.

Important symbols/configuration:
- `FPS` owns the transformation; `X86FPStackifierLegacy`/`X86FPStackifierPass` are wrappers.
- Cross-block stack agreement is modeled with `LiveBundle`, keyed by `EdgeBundles`.
- Runtime stack model uses `Stack[8]`, `StackTop`, and `RegMap`; helper methods like `pushReg`, `popReg`, `moveToTop`, `duplicateToTop`, `adjustLiveRegs`, `shuffleStackTop` mutate both model and emitted code.
- Instruction classes are driven from `TSFlags & X86II::FPTypeMask` and dispatched to handlers such as `handleZeroArgFP`, `handleTwoArgFP`, `handleCompareFP`, `handleSpecialFP`.
- Large static opcode tables (`OpcodeTable`, `PopTable`, `ForwardST0Table`, etc.) map pseudos to concrete x87 encodings.

Dependencies/integration:
- Depends on `EdgeBundles` analysis for consistent live-in/live-out stack layouts across CFG edges.
- Uses `LiveRegUnits` to recompute kill/dead flags for FP regs before stackification.
- Handles calls, returns, copies, implicit defs, fake uses, and inline asm with dedicated logic because they interact with the physical x87 stack directly.

Risks:
- This pass is stateful and mutation-heavy; any mismatch between `Stack`, `RegMap`, and emitted instructions is catastrophic.
- Inline asm handling is complex and relies on exact operand-flag conventions (`t`, `u`, `f`, clobbers/defs/uses); malformed asm constraints surface as generic errors.
- Return/call handling assumes strict x87 ABI conventions and asserts on unexpected layouts.
- Several operations drop debug numbers after rewriting, so debug fidelity is intentionally reduced in transformed regions.

Study notes:
- The core idea is “register-file illusion over a stack machine”: pseudos are allocated like registers first, then this pass serializes them into legal x87 stack traffic.
- `bundleCFGRecomputeKillFlags`, `setupBlockStack`, and `finishBlockStack` are the cross-block backbone; the per-instruction handlers make sense once that model is understood.
- `handleSpecialFP` is the catch-all for non-regular cases and is the highest-value place to study unusual ABI/inline-asm interactions.
