# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/Target.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/Target.cpp`
- Purpose: MIPS `ExegesisTarget` implementation.
- Important symbols:
  - Debug-only `isInvalidMemoryInstr()` screens unsupported memory forms.
  - `fillMemoryOperands()` assumes a specific MIPS I-form memory operand layout.
  - `loadImmediate()` synthesizes GPR32/GPR64 immediate materialization sequences.
  - `setRegTo()` supports only GPR classes reliably.
  - `InitializeMipsExegesisTarget()` registers the singleton target.
- Dependencies: generated `MipsGenExegesis.inc`, target opcodes/register classes, `ExegesisTarget`.
- Integration role: provides scratch-memory register choice, operand filling, opcode availability, and register initialization for MIPS snippets.
- Risks:
  - Memory operand support is narrow; FI/Other forms are rejected only in debug builds.
  - `loadImmediate()` only handles values up to 32 bits and falls through to `llvm_unreachable()` otherwise.
  - Non-GPR initialization prints a warning and returns empty code, so benchmarks may become unreliable.
