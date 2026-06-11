# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.h`
- Purpose: declaration surface for the Wasm `CallLowering` specialization.
- Important symbols: `WebAssemblyCallLowering` overrides `canLowerReturn`, `lowerReturn`, `lowerFormalArguments`, and `lowerCall`.
- Integration/risk/study notes: header is thin; the actual ABI policy lives entirely in the `.cpp`, so this file mainly marks the GlobalISel extension points.
