# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2ni-32-intel.s

Source group: `group-006972-0d0c44fbc419`
Grouped report: `Docs/researches/groups/group-006972-0d0c44fbc419_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2ni-32-intel.s`
Purpose: 32-bit Intel-syntax MC encoding test for AVX10.2/VNNI-style instructions, covering FP16 VNNI, INT8 VNNI, INT16 VNNI, and `vmpsadbw`. It validates exact encodings under `llvm-mc -triple i386`.

Important symbols/configuration:
- `RUN:` uses `-x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Major instruction groups:
  - FP16 VNNI: `vdpphps`
  - INT8 VNNI: `vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`
  - INT16 VNNI: `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, `vpdpwuuds`
  - `vmpsadbw` with immediate operand `123`
- Each group covers register forms, masked/zero-masked forms, memory operands, broadcasts, and `xmm/ymm/zmm` widths.
- A notable pattern is mixed legacy VEX and EVEX expectations: unmasked `xmm/ymm` VNNI INT8/INT16 forms often use VEX, while masked or `zmm` forms require EVEX.

Dependencies/integration role:
- Exercises assembler recognition of AVX10.2 new-instruction encodings in 32-bit mode, including operand-size-dependent broadcast rules and immediate encoding.
- Serves as a regression suite for Intel-syntax parsing and for mode-sensitive address encoding on i386.

Risks:
- Encoding expectations are architecture-mode specific; porting or refactoring parser/encoder logic can easily regress only 32-bit cases.
- Mixed VEX/EVEX expectations are subtle and easy to accidentally normalize incorrectly.
- The file is incomplete semantically by design: it checks encode/disassemble stability, not execution behavior or feature gating diagnostics.

Study notes:
- Compare unmasked `vpdp*` `xmm/ymm` forms against masked ones to see when EVEX becomes mandatory.
- Broadcast arity scales with vector width, e.g. `{1to4}`, `{1to8}`, `{1to16}`.
- `vmpsadbw` is a useful contrast case because it adds an immediate byte while still following the same width/mask/addressing matrix.
