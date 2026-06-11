# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-A.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-A.yaml`
Purpose: baseline XRay trace input for graph-diff style comparisons. Important config is a simple header with `cycle-frequency: 1` and one balanced enter/exit pair for func-ids `1..9` and `11`, with increasing durations. Dependencies are XRay YAML trace readers and any external instrmap/name resolution. Integration role is providing a stable “A” dataset; risk is low and limited to exact TSC deltas.
