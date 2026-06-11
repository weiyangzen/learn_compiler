# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixFunctionBitcasts.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixFunctionBitcasts.cpp`
- Purpose: `FixFunctionBitcasts` is a `ModulePass` that rewrites mismatched function-type bitcasts into wrapper functions so wasm’s stricter caller/callee signature matching is preserved.
- Important symbols/configuration: `findUses` recursively follows bitcasts and `GlobalAlias` users to collect call sites whose `CallBase` function type differs from the callee’s real type. `createWrapper` synthesizes a private wrapper or, for impossible mismatches, an `unreachable` wrapper.
- Dependencies: operates at LLVM IR level using `IRBuilder`, `FunctionType`, `CallBase`, `BitCastOperator`, `GlobalAlias`, `DataLayout`, and `CastInst::isBitOrNoopPointerCastable`.
- Integration role: this is an ABI-correctness repair pass before codegen. It handles common “sloppy” LLVM-level function bitcast idioms by dropping extra args, filling missing args with `poison`, dropping unused returns, synthesizing poison returns, or inserting no-op pointer/int-like casts where legal.
- Special handling: if the module has a `main` whose type is not the standard `(i32, ptr)->i32` form but matches the pass’s `shouldFixMainFunction` rule, it fabricates a call to force wrapper creation, then renames the wrapper to `main` and the original to `__original_main`.
- Failure mode policy: when parameter/return mismatches cannot be represented safely for wasm, especially non-castable scalar mismatches, it emits a wrapper containing only `unreachable` instead of producing an invalid module or hard compile-time failure.
- Risks: comments explicitly note incomplete coverage; it only catches cases visible through the def-use chain from the function value. Struct-typed mismatches are treated conservatively because wasm-level equivalence is unknown here.
- Study notes: `createWrapper` is the key routine. Pay attention to the “wrapper not needed” fast path versus the “invalid wrapper with unreachable” path; they represent very different semantic judgments.
