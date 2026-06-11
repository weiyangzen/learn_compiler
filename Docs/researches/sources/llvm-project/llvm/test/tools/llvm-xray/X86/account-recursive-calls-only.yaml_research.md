# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only.yaml`
Purpose: tests `--recursive-calls-only` on a trace where func-id `3` truly recurses. Important config is `cycle-frequency: 2601000000`, so results are checked in seconds, and the trace includes both non-recursive and recursive invocations across ids 1–3. Dependencies are recursion detection and latency aggregation. Integration role is making sure only recursive frames survive the filter; risk is floating-point formatting sensitivity.
