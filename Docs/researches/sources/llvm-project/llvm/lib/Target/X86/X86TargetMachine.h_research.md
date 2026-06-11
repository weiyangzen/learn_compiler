# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetMachine.h

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetMachine.h`
- Purpose: declares `X86TargetMachine`, the main X86 backend target-machine class.
- Important symbols/configuration:
  - Owns `TLOF`, a mutable per-function `SubtargetMap`, and `IsJIT`.
  - Declares overrides for subtarget lookup, TTI, pass config creation, MIR YAML serialization/parsing, pass-builder callbacks, full codegen pipeline build, schedulers, and no-op addrspace cast logic.
  - Explicitly deletes parameterless `getSubtargetImpl()` to enforce per-function subtargets.
- Dependencies:
  - Includes `X86Subtarget.h` and LLVM target-machine infrastructure.
- Integration role:
  - Serves as the public interface consumed by the rest of LLVM when invoking X86 codegen.
  - The declaration makes clear which functionality is customized in the `.cpp`: pipeline construction, object-file lowering, MIR info handling, and schedulers.
- Risks:
  - `SubtargetMap` mutability implies cache lifetime/state concerns; `reset()` is the explicit invalidation hook.
  - Because per-function subtargets are mandatory, any caller assuming a global/default subtarget would be incorrect.
- Study notes:
  - This header is mostly structural; the interesting behavior is in `.cpp`.
  - The deleted default-subtarget API is an important design constraint for understanding why attribute-derived keys exist.
