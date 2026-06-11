# Research: sources/llvm-project/llvm/lib/Target/X86/X86SpeculativeLoadHardening.cpp

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SpeculativeLoadHardening.cpp`
- Purpose: implements the X86 machine-function pass for Speculative Load Hardening (SLH), mitigating Spectre v1-style mis-speculation by tracking a poison predicate through MIR CFG edges and using it to harden load addresses, loaded values, returns, and some indirect control-flow targets.
- Important symbols/configuration:
  - `X86SpeculativeLoadHardeningLegacy` and `X86SpeculativeLoadHardeningPass::run` provide legacy/new PM entry points.
  - Hidden `cl::opt`s control behavior: `x86-speculative-load-hardening`, `x86-slh-lfence`, `x86-slh-post-load`, `x86-slh-fence-call-and-ret`, `x86-slh-ip`, `x86-slh-loads`, `x86-slh-indirect`.
  - `PredState` carries `InitialReg`, all-ones `PoisonReg`, register class, and `MachineSSAUpdater`.
  - `BlockCondInfo` summarizes per-block conditional terminators for CFG tracing.
  - Numerous `STATISTIC`s expose instrumentation volume and tracing coverage.
- Dependencies:
  - Heavy use of MIR infrastructure: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, `MachineSSAUpdater`.
  - X86-specific helpers/instructions from `X86InstrInfo`, `X86Subtarget`, `X86::*` opcodes, and condition-code helpers.
  - Relies on subtarget feature queries such as `hasBMI2`, `hasAVX2`, `hasAVX512`, `hasVLX`, and PIC/code-model checks.
- Integration role:
  - `run()` gates on the force-enable flag or IR function attribute `Attribute::SpeculativeLoadHardening`.
  - Performs CFG preparation (`canonicalizePHIOperands`, `collectBlockCondInfo`), inserts predicate-state setup at entry, traces through CFG with inserted `cmov`s or optional `LFENCE`s, then hardens instructions block-by-block.
  - Interprocedural mode merges predicate state into high bits of `RSP` across calls/returns and re-extracts it on function entry and EH pads.
  - Also mitigates indirect-branch target mismatch within a function and hardens indirect call/jump target registers against speculative-store attacks.
- Risks:
  - Explicitly 64-bit only; multiple `FIXME`s note missing 32-bit support.
  - Several fatal/unimplemented paths: unexpected loading calls/jumps, unsupported terminator sequences around indirect branches, 16/32-bit indirect branches, non-Itanium EH assumptions.
  - Correctness depends on careful EFLAGS preservation and on pass placement after CFG-shaping passes; comments note LLVM’s `LFENCE` model limitations.
  - Some heuristics are intentionally approximate: load-dependence tracking is block-local and conservative, post-load sinking only handles narrow cases, and partial hardening reuse via `AddrRegToHardenedReg` may be subtle.
- Study notes:
  - Core mental model: poison state is `0` when safe and `-1` when mis-speculated; OR-ing with it either preserves data or smears to all ones.
  - The file mixes control-flow hardening (`tracePredStateThroughCFG`) and data hardening (`tracePredStateThroughBlocksAndHarden`); reading those two routines in order gives the design fastest.
  - Helper hotspots: `splitEdge`, `unfoldCallAndJumpLoads`, `hardenLoadAddr`, `hardenValueInRegister`, `tracePredStateThroughCall`.
