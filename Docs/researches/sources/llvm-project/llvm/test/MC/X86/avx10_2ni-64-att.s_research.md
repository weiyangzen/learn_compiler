# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2ni-64-att.s

Source group: `group-006972-0d0c44fbc419`
Grouped report: `Docs/researches/groups/group-006972-0d0c44fbc419_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2ni-64-att.s`
Purpose: 64-bit AT&T-syntax companion to the previous AVX10.2 NI test. It validates the same instruction families and encoding rules, but through AT&T operand order and x86_64 addressing.

Important symbols/configuration:
- `RUN:` is simpler: `llvm-mc -triple x86_64 --show-encoding %s | FileCheck %s`.
- Instruction families mirror the Intel-syntax file: `vdpphps`, the `vpdp*` INT8/INT16 families, and `vmpsadbw`.
- The test emphasizes AT&T syntax conventions:
  - Source-before-destination operand order
  - `%` register prefixes
  - immediates with `$`
  - memory operands like `291(%r8,%rax,4)` and RIP-relative broadcasts `(%rip){1toN}`
- Uses high-numbered registers (`%xmm24`, `%zmm24`, `%r14`, `%r8`) to exercise EVEX register extension bits.

Dependencies/integration role:
- Covers AT&T parser/printer plus x86_64 EVEX/VEX encoding in LLVM MC.
- Complements the Intel-syntax/i386 file by proving the same opcodes survive a different frontend syntax and 64-bit addressing/register-extension path.

Risks:
- Operand-order mistakes are a common hazard in AT&T tests; these checks are sensitive to parser/frontend regressions rather than just encoder regressions.
- High-register and RIP-relative cases are important because they stress EVEX prefix fields and 64-bit addressing simultaneously.
- As with the Intel version, the repetition makes maintenance error-prone.

Study notes:
- The test is best read in families: register-only matrix, then memory/broadcast matrix for `xmm`, `ymm`, `zmm`.
- Compare this file with the 32-bit Intel version to separate syntax differences from true encoding-mode differences.
- `vmpsadbw` shows immediate placement in AT&T form: `$imm, src2, src1, dst`.
