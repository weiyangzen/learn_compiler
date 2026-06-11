# Research: sources/llvm-project/llvm/test/MC/X86/apx/kmov-intel.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/kmov-intel.s`
Intel-syntax mirror of `kmov-att.s`, using explicit memory sizes and destination-first operand order. Integration role is syntax normalization for the same mask/GPR/APX matrix; the `CHECK-NOT` split is still important because it asserts where `{evex}` should stop appearing.
