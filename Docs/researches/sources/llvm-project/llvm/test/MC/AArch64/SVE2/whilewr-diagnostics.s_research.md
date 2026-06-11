# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilewr-diagnostics.s`
Negative test for `whilewr`, parallel to `whilerw-diagnostics.s`. It locks rejection of `sp`, mixed-width GPRs, and 32-bit forms.

Risk/study note: because only bad cases are present, the intended operand contract is inferred from the paired positive test. Integration role is parser diagnostics for the `whilewr` mnemonic.
