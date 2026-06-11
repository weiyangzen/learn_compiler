# Research: sources/llvm-project/llvm/lib/Target/X86/X86FixupSetCC.cpp

Source group: `group-006616-897a2145dc10`
Grouped report: `Docs/researches/groups/group-006616-897a2145dc10_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupSetCC.cpp`
Purpose: fixes the classic `setcc` + `movzx` zero-extension pattern after instruction selection to avoid partial-register stalls and sometimes reduce code size. Preferred rewrites are `xor-zero + setcc` or `setzucc`-based sequences on targets with zero-upper support.

Important symbols/configuration:
- `fixupSetCC` is the whole transform; legacy/new-PM wrappers are thin.
- It looks for `X86::SETCCr` or `X86::SETZUCCr` whose GR8 result feeds `X86::MOVZX32rr8`.
- `ST->hasZU()` selects `SETZUCCr`/`IMPLICIT_DEF` path; otherwise it inserts `MOV32r0` before the last eflags-defining instruction.
- Register class restriction is critical: 64-bit uses `GR32RegClass`; 32-bit uses `GR32_ABCDRegClass`.

Dependencies/integration:
- Uses `MachineRegisterInfo` def-use walks and target register classes from `X86Subtarget`.
- Rewrites `MOVZX32rr8` into `INSERT_SUBREG` of an 8-bit `setcc` result into a zeroed 32-bit virtual register.
- Redirects debug instruction numbers through `makeDebugValueSubstitution`.

Risks:
- It only tracks the most recent `EFLAGS` def in a linear scan; correctness depends on the local instruction order being the relevant producer for the `setcc`.
- It accepts extra uses of the `setcc` result, so non-`movzx` uses remain; that is intended but worth remembering when tracing dataflow.
- If regclass constraining fails, it silently keeps the original pattern.

Study notes:
- This is a narrow peephole, but it is very target-specific and microarchitecture-motivated.
- The `SETZUCCr` path avoids an explicit zeroing instruction by materializing the upper bits separately with `IMPLICIT_DEF` + `INSERT_SUBREG`.
