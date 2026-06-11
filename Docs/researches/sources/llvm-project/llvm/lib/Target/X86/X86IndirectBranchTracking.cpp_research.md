# Research: sources/llvm-project/llvm/lib/Target/X86/X86IndirectBranchTracking.cpp

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86IndirectBranchTracking.cpp`
- Purpose: machine pass that inserts `ENDBR32`/`ENDBR64` for CET indirect-branch tracking (IBT) at function/block entry points that may be reached indirectly.
- Important symbols/config:
  - Hidden flag `x86-indirect-branch-tracking` can enable the pass explicitly.
  - `addENDBR` inserts an ENDBR only if the target-appropriate opcode is not already present.
  - `needsPrologueENDBR` keys off `doesNoCfCheck`, code model, address-taken status, and linkage.
  - `runIndirectBranchTracking` checks module flag `cf-protection-branch`, JIT+CET state, address-taken MBBs, `returns_twice` callees, and EH landing-pad shapes.
- Dependencies: `X86InstrInfo`, `X86Subtarget`, `X86TargetMachine`, `MachineModuleInfo`, module flags, EH model, and machine basic block metadata like `isMachineBlockAddressTaken()` / `isIRBlockAddressTaken()`.
- Integration role: late MIR hardening pass that prepares machine code for CET-enabled environments; it complements call lowering features like `nocf_check` and CFG-related handling elsewhere.
- Risks:
  - EH handling is model-specific (`SjLj` vs others) and walks label/insertion positions manually; small control-flow layout changes could misplace ENDBR.
  - `returns_twice` handling inserts after a call; correctness depends on preserving intended re-entry points.
  - Module flags and command-line flag interactions determine whether the pass runs; missing flags can silently disable protection.
- Study notes: the pass is structurally simple. The interesting parts are the policy gates (`needsPrologueENDBR`) and special insertion points for EH/`returns_twice`, not the instruction emission itself.
