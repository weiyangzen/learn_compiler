# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInstSimplify.cpp

Source group: `group-006677-3b8963cdd80e`
Grouped report: `Docs/researches/groups/group-006677-3b8963cdd80e_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInstSimplify.cpp`
Purpose: lightweight loop-local simplification pass that repeatedly folds instructions in loop bodies without changing CFG shape.

Important symbols/configuration:
- `simplifyLoopInst` is the whole transform.
- `NumSimplified` tracks successful replacements.
- Uses two rotating `SmallPtrSet`s (`ToSimplify`, `Next`) to restrict later iterations to instructions affected by earlier rewrites.
- Tracks `VisitedPHIs` to detect when PHI-dependent convergence requires another pass.

Dependencies/integration:
- Relies on `InstructionSimplify` via `simplifyInstruction` with `SimplifyQuery(DL, TLI, DT, AC)`.
- Requires `LoopInfo::replacementPreservesLCSSAForm` before replacing uses.
- Optionally updates MemorySSA with `MemorySSAUpdater`, including replacing memory uses when the simplified value is another instruction with a memory access.
- Uses `RecursivelyDeleteTriviallyDeadInstructions` for batched cleanup.

Key implementation roles:
- Traverses the loop in reverse postorder (`LoopBlocksRPO`) so defs are usually seen before non-PHI uses.
- First iteration attempts all instructions; later iterations only revisit touched users and already-seen PHIs.
- Dead instructions are collected lazily and deleted after each full pass over the loop.

Risks:
- It intentionally does not simplify uses outside the loop except LCSSA-safe replacement checks; that containment assumption is important.
- PHI-driven fixed-point iteration is the main subtlety; missing a requeue would cause incomplete simplification, over-queuing would cost compile time.
- MemorySSA updates only happen when both old and replacement instructions have memory accesses; other simplifications rely on later deletion/update machinery.

Study notes:
- This is a utility cleanup pass, not a structural loop transform.
- The interesting part is the convergence strategy around PHIs and selective reprocessing, not the simplification rules themselves.
- Good companion file when studying how LLVM preserves LCSSA and MemorySSA during local rewrites.
