# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-B.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-B.yaml`
Purpose: alternate XRay trace used against graph-diff-A to expose duration changes and a function-set difference. Important differences are altered latencies per func-id and `10` appearing where A has `11`. Dependencies are the same XRay YAML reader/comparison tooling. Integration role is a contrasting dataset for diff tests; risk is only that expected diffs are trace-shape dependent.
