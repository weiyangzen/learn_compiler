# Research: sources/llvm-project/llvm/lib/Target/X86/X86ReturnThunks.cpp

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ReturnThunks.cpp`
- Purpose: machine-function pass that replaces direct `ret` instructions with a jump to `__x86_return_thunk` when the function has the `FnRetThunkExtern` attribute.
- Important symbols/configuration:
  - Pass identifiers: `PASS_KEY`, `DEBUG_TYPE`, `X86ReturnThunksPassName`.
  - Shared implementation `runX86ReturnThunks(MachineFunction&)`.
  - Both legacy and new-pass-manager entry points are provided: `X86ReturnThunksLegacy` and `X86ReturnThunksPass::run`.
  - Uses target mode to pick `RET64` vs `RET32`.
  - Optional `CS_PREFIX` emission is controlled by module flag `indirect_branch_cs_prefix`.
  - Replacement sequence is `CS_PREFIX` (optional) + `TAILJMPd __x86_return_thunk`.
- Dependencies visible here:
  - `X86InstrInfo`, `X86Subtarget`, machine IR classes, module flags, function attributes.
- Integration role:
  - Late machine pass for a narrow security mitigation path, documented as a minimal RetBleed-oriented implementation.
  - Preserves CFG analyses when modified because it replaces terminators in-place without changing basic-block structure.
- Risks:
  - Only matches plain `RET32`/`RET64`, not the wider family of return-like opcodes.
  - Skips transformation for the thunk function itself by name, so naming is part of correctness.
  - Behavior is attribute-driven; missing or mis-propagated function attributes would silently disable mitigation.
- Study notes:
  - The file explicitly says this overlaps conceptually with retpoline thunk machinery but intentionally avoids merging for now.
  - This is a good example of a narrowly scoped security pass that works entirely at machine-instruction level.
