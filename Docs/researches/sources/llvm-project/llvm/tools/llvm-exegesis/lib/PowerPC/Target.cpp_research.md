# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/PowerPC/Target.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PowerPC/Target.cpp`
- Purpose: PowerPC `ExegesisTarget` implementation.
- Important symbols:
  - `getScratchMemoryRegister()` uses `R13/X13` despite ABI reservation because benchmarks are single-threaded.
  - `fillMemoryOperands()` handles tied-register offset quirks and X-form memory ops.
  - `setRegTo()` covers GPR, scalar FP, vector, and VSX classes via scratch GPR `X11`.
  - `InitializePowerPCExegesisTarget()` registers the target.
- Dependencies: generated `PPCGenExegesis.inc`, PPC opcodes/register classes.
- Integration role: PowerPC-specific operand materialization and register initialization.
- Risks:
  - Several register classes are initialized approximately, not bit-exactly, especially 128-bit/vector cases.
  - Unsupported SPE and other unknown classes only warn and return empty sequences.
