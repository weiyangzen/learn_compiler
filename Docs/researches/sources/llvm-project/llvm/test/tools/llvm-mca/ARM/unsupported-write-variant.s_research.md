# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/unsupported-write-variant.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/unsupported-write-variant.s`
- Purpose: negative test expecting `llvm-mca` to fail on an ARM Swift instruction whose write variant cannot be resolved.
- Important visible checks: `RUN` uses `not llvm-mca ... 2>&1`, the instruction is `add r3, r1, r12, lsl #2`, and `FileCheck` expects `error: unable to resolve scheduling class for write variant.` with the offending instruction echoed back.
- Integration/risk/study notes: `XFAIL: *` and the `D54648` comment show this is intentionally parked in a transitional state. The main risk is maintenance drift: once the underlying bug is fixed, the test should stop being globally expected-fail and likely be rewritten.
