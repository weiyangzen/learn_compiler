# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-instrmap.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-instrmap.yaml`
Purpose: common synthetic instrumentation map for many XRay tests. Important symbols/config are ids `1..11`, fake `address`/`function` values, `function-enter` and `function-exit` kinds, and `always-instrument: true`. Dependencies are XRay tools that need id-to-function metadata but not real code addresses. Integration role is shared test scaffolding; risk is none beyond consumers assuming these addresses are meaningful.
