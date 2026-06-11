# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.h

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.h`
Purpose: declares the WebAssembly TTI implementation and its overridden optimizer hooks.

Important symbols/configuration:
- `WebAssemblyTTIImpl final : BasicTTIImplBase<WebAssemblyTTIImpl>`
- Cached pointers `ST` and `TLI`
- Overrides spanning scalar, vector, memory, reduction, unrolling, sinking, and intrinsic-combine behavior

Dependencies:
- Includes `WebAssemblyTargetMachine.h` and `BasicTTIImpl.h`

Integration role:
- Adapter between WebAssembly backend internals and LLVM’s generic optimization framework.
- Constructs from `WebAssemblyTargetMachine` plus `Function`, selecting the function’s subtarget.

Risks:
- TTI behavior is tightly coupled to `WebAssemblySubtarget` and `WebAssemblyTargetLowering`; mismatches there can silently skew optimization decisions.
- Exposes many override points, so backend changes can have optimizer impact far from codegen.

Study notes:
- The header is useful as an index of wasm-specific optimization hooks implemented in the `.cpp`.
- `enableInterleavedAccessVectorization() == true` shows an explicit vectorizer policy choice.
