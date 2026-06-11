# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilege.s`
Positive/feature-gating test for `whilege` encodings across `.b/.h/.s/.d` and 32-bit vs 64-bit scalar forms. Important checks: `CHECK-INST`, exact bytes in `CHECK-ENCODING`, rejection without SVE2/SME, object round-trip via `llvm-objdump`, and `<unknown>` output when disassembling without `+sve2`.

Dependencies/integration: `llvm-mc`, `llvm-objdump`, `FileCheck`, features `+sve2` and `+sme`. Study note: this file is mainly an ABI/encoding contract; it shows `whilege` is shared between SVE2 and SME and that element suffix and GPR width both affect opcode fields.
