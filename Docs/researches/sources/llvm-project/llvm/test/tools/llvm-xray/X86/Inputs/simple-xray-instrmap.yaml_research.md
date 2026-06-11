# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-xray-instrmap.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-xray-instrmap.yaml`
Purpose: more realistic XRay instrumentation-map fixture with concrete 64-bit addresses and tail-exit records. Important symbols are ids `1..3` and kinds `function-enter`, `tail-exit`, and `function-exit`. Dependencies are XRay readers that care about true tail-exit encoding. Integration role is specialized scaffolding for tail-call-aware tooling; risk is that it is partial and only covers three ids.
