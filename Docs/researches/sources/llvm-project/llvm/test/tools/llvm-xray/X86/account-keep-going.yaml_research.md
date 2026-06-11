# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-keep-going.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-keep-going.yaml`
Purpose: verifies `llvm-xray account -k` skips bad records and still reports valid accounted calls. Important trace shape is nested `1 -> 2 -> 3`, valid exit for `3`, then spurious exit for `1`, which leaves only func-id `3` in the final summary. Dependencies are keep-going mode and the simple instrmap. Integration role is partial-recovery coverage; risk is intentional data loss semantics being changed.
