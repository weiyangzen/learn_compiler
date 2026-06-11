# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-simple-case.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-simple-case.yaml`
Purpose: minimal graph-output smoke test for empty, count, and time edge labels. Important data is a single balanced call and a real `cycle-frequency`, producing a very small scientific-notation time. Dependencies are graph generation and edge-label formatting. Integration role is end-to-end sanity coverage for DOT output; risk is formatting drift.
