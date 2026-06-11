# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetMachine.cpp

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetMachine.cpp`
- Purpose: defines `X86TargetMachine`, target initialization, per-function subtarget caching, object-file selection, relocation/code-model defaults, MIR YAML hooks, schedulers, TTI creation, and the legacy X86 pass pipeline.
- Important symbols/configuration:
  - Hidden knobs: `x86-machine-combiner`, `x86-tile-ra`.
  - `LLVMInitializeX86Target()` registers both X86 target machines and a large set of legacy passes, including SLH and APX-suppression.
  - `createTLOF`, `getEffectiveRelocModel`, and `getEffectiveX86CodeModel` derive target defaults from triple/JIT/config.
  - `getSubtargetImpl(const Function&)` builds a subtarget-cache key from CPU, tune CPU, feature string, soft-float, and vector-width attributes, then instantiates `X86Subtarget`.
  - `X86PassConfig` defines pass-pipeline hooks from IR passes through pre-emit.
- Dependencies:
  - Cross-connects nearly every major X86 backend subsystem: ISel, GlobalISel, scheduling, tile RA, CFG hardening, TLS cleanup, CFI/CFGuard, retpolines, LVI hardening, APX suppression, object files.
  - Relies on `TargetPassConfig`, `CodeGenTargetMachineImpl`, and LLVM codegen pass IDs.
- Integration role:
  - This is the orchestration point tying the other files together.
  - Pass ordering matters:
    - `addPreRegAlloc()` runs `X86SuppressAPXForRelocation`, then `X86SpeculativeLoadHardening`, then flags-copy lowering and dynamic alloca expansion.
    - `addPreEmitPass2()` runs speculative-execution side-effect suppression after CFG-modifying passes, followed by indirect/return thunks and LVI return hardening.
  - Subtarget caching makes feature/attribute differences per function visible to downstream passes.
- Risks:
  - Pipeline comments explicitly note correctness sensitivity around speculative-execution mitigations and `LFENCE` motion.
  - Subtarget cache key construction must stay aligned with any per-function option that changes codegen; missing a key component can cause stale/wrong subtargets.
  - JIT vs non-JIT defaults materially change relocation/code model behavior.
- Study notes:
  - Best reading path: `LLVMInitializeX86Target` for registered pieces, then `getSubtargetImpl`, then `X86PassConfig` hooks in execution order.
  - The pass pipeline documents where security mitigations are intended to sit relative to CFG shaping and emission.
