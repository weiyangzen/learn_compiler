# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f16f32mm.s`
Purpose: positive tests for `fmmla z*.s, z*.h, z*.h` under `+sve,+sve-f16f32mm`, including re-disassembly/re-encoding verification. Important config includes the extra round-trip pipeline through `sed` and `llvm-mc -disassemble -show-encoding`, which hardens textual and binary stability. Integration role is specialized feature-gating and encoding coverage for the FP16->FP32 matrix multiply extension. Risk is dependence on external `sed` behavior and exact disassembly formatting. Study note: the file also includes an initial `movprfx`, but unlike many other tests it is only checked as part of the instruction stream, not as a legality edge case.
