# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-deduce-tail-call.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-deduce-tail-call.yaml`
Purpose: tests `llvm-xray account -d` sibling/tail-call deduction when an exit record is missing for a caller. Important behavior is the synthetic call trace `1 -> 2 -> 3`, then exit `3`, then exit `1`, with expected accounted latencies for all three ids. Dependencies are the simple instrmap and accounting logic with deduction enabled. Integration role is validating nontrivial stack repair; risk is acknowledged approximation because func 2’s time is inferred, not directly observed.
