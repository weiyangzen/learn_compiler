# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.cpp`
Purpose: main WebAssembly backend target-machine implementation, backend pass registration, target option setup, feature coalescing/stripping, and pass pipeline definition.

Important symbols/configuration:
- CLI options:
  - `wasm-disable-explicit-locals`
  - `enable-emscripten-cxx-exceptions`
  - `enable-emscripten-sjlj`
  - `wasm-enable-eh`
  - `wasm-enable-sjlj`
  - `wasm-use-legacy-eh`
- `LLVMInitializeWebAssemblyTarget()`
- `basicCheckForEHAndSjLj(TargetMachine*)`
- `WebAssemblyTargetMachine` ctor/dtor and subtarget lookup methods
- Nested `CoalesceFeaturesAndStripAtomics : ModulePass`
- Nested `WebAssemblyPassConfig : TargetPassConfig`

Dependencies:
- Large integration surface: pass registry, GlobalISel, MIR YAML, IR passes, CodeGen passes, WebAssembly-specific lowering/CFG/debug/stackification passes
- Uses `WebAssemblyFeatureKV` for serialized feature strings
- Uses `LowerAtomicPass`, thread-local stripping, and module flags

Integration role:
- Registers the target and every WebAssembly backend pass.
- Enforces EH/SjLj flag compatibility and wires `TargetOptions` invariants.
- Forces WebAssembly-specific codegen defaults: trap lowering, function/data sections, unique section names.
- Coalesces per-function feature sets into one module-wide feature string and strips atomics/TLS when unsupported.
- Defines the full pass pipeline from IR preparation through final MC-lowering prepass.

Risks:
- `CoalesceFeaturesAndStripAtomics::runOnModule` always returns `true`; conservative but can perturb pass manager invalidation/optimization assumptions.
- Feature coalescing removes per-function `target-cpu` and `target-features`, intentionally flattening heterogeneity.
- Atomics/TLS stripping is bidirectionally coupled: if one is stripped and the other was not, it strips the other too for safety.
- EH/SjLj configuration matrix is policy-heavy and easy to break when adding new modes.
- Several passes are deliberately disabled because wasm uses virtual-register-based value semantics and structured CFG constraints.

Study notes:
- This file is the best map of backend phase ordering.
- The sequence around `RegStackify -> RegColoring -> CFGSort -> CFGStackify -> ExplicitLocals` is especially important for understanding wasm code emission.
- The “shared-mem disallowed” module flag records semantic downgrades caused by stripping unsupported atomics/TLS.
