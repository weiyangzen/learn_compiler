# Research: sources/llvm-project/llvm/lib/Target/X86/X86InsertVZeroUpper.cpp

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InsertVZeroUpper.cpp`
- Purpose: inserts `vzeroupper` before calls/returns that may transition from AVX/AVX512 use back into SSE code, avoiding AVX-to-SSE transition penalties.
- Important symbols/config:
  - Hidden flag `x86-use-vzeroupper` controls enablement.
  - `BlockExitState` models per-block AVX upper-lane cleanliness: `PASS_THROUGH`, `EXITS_CLEAN`, `EXITS_DIRTY`.
  - `BlockState` records exit state, dedup state for dirty-successor propagation, and `FirstUnguardedCall`.
  - Helpers: `isYmmOrZmmReg`, `clobbersAllYmmAndZmmRegs`, `hasYmmOrZmmReg`, `callHasRegMask`, `processBasicBlock`, `addDirtySuccessor`.
  - Main algorithm `insertVZeroUpper` does a fast function-level YMM/ZMM usage check, a first pass to classify blocks and local insertions, then a worklist pass to guard calls in successors of dirty blocks.
- Dependencies: post-regalloc MIR (`NoVRegs` required), `MachineRegisterInfo` liveins/physreg liveness, reg masks on calls, subtarget AVX capability and `insertVZEROUPPER()` policy.
- Integration role: a late performance pass after register allocation that reasons about physical YMM/ZMM state across CFG edges and inserts the cleanup instruction only where needed.
- Risks:
  - The analysis assumes `vzeroupper` only matters for Y/ZMM0-15, matching the instruction semantics; AVX512 high registers are intentionally ignored.
  - Calls without reg masks are skipped as special helpers; if such helpers can still trigger transition-sensitive behavior, this pass will miss them.
  - CFG-sensitive propagation is intentionally conservative; it may over-insert or miss opportunities to hoist into predecessors.
- Study notes: the useful mental model is “dirty AVX upper lanes flow through CFG until explicitly cleaned.” The two-phase local-scan plus dirty-successor propagation is the core design.
