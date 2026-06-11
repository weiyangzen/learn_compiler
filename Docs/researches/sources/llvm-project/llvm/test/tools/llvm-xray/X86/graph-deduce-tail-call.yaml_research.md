# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-deduce-tail-call.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-deduce-tail-call.yaml`
Purpose: graph-mode analogue of sibling-call deduction. Important behavior is that the missing exit for func-id `2` still yields a three-edge chain `F0 -> F1 -> F2 -> F3`, with either empty labels, counts, or inferred timing labels depending on `-e`. Dependencies are deduction mode and graph aggregation. Integration role is validating repaired call graphs, not just repaired latency tables; risk is the same approximation caveat as the accounting test.
