# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/DataFlowSanitizer.cpp

Source group: `group-006665-8064bb0cfdf7`
Grouped report: `Docs/researches/groups/group-006665-8064bb0cfdf7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/DataFlowSanitizer.cpp`

Purpose: implements LLVM’s DataFlowSanitizer module pass. It instruments IR to propagate per-byte taint labels and optional origins through values, memory, calls, returns, and selected control-flow/data events, using TLS and shadow/origin memory mappings.

Important symbols/configuration:
- Shadow/origin model constants: `ShadowWidthBits = 8`, `OriginWidthBits = 32`, `ArgTLSSize = 800`, `RetvalTLSSize = 800`, `ShadowTLSAlignment`, `MinOriginAlignment`.
- CLI flags control behavior in detail: ABI lists (`ClABIListFiles`), pointer/offset taint combination (`ClCombinePointerLabelsOnLoad/Store`, `ClCombineOffsetLabelsOnGEP`, `ClCombineTaintLookupTables`), debug/event callbacks, select-control-flow tainting, origin tracking (`ClTrackOrigins`), wrapper/personality handling, and global renaming.
- `MemoryMapParams` plus per-arch constants (`Linux_AArch64_MemoryMapParams`, `Linux_X86_64_MemoryMapParams`, `Linux_LoongArch64_MemoryMapParams`, `Linux_S390X_MemoryMapParams`) define application→shadow/origin address translation.
- `DFSanABIList`: wraps `SpecialCaseList` queries for function/module/global categories such as `uninstrumented`, `functional`, `discard`, `custom`, `force_zero_labels`, `skip`.
- `TransformedFunction` and `transformFunctionAttributes(...)`: describe/customize rewritten wrapper signatures while preserving call-site attributes.
- `DataFlowSanitizer`: module-level owner for runtime declarations, ABI decisions, mapping logic, and orchestration.
- `DFSanFunction`: per-function instrumentation state, including shadow/origin caches, TLS helpers, local alloca shadow/origin mapping, PHI fixups, and origin-store thresholding.
- `DFSanVisitor`: `InstVisitor` that instruments individual instructions.

Dependencies and mechanics:
- Module initialization (`initializeModule`) is Linux-only and arch-restricted to aarch64/x86_64/loongarch64/systemz; unsupported targets call `report_fatal_error`.
- Runtime integration is explicit: declares many `__dfsan_*` helpers/callbacks and tracks them in `DFSanRuntimeFunctions` to avoid reinstrumentation.
- ABI rewriting is central. Instrumented functions get a `.dfsan` suffix; uninstrumented ones may get `dfsw$`/`dfso$` wrappers or custom `__dfsw_/__dfso_` shims depending on `WrapperKind`.
- Argument/return shadow/origin transport uses TLS globals `__dfsan_arg_tls`, `__dfsan_retval_tls`, `__dfsan_arg_origin_tls`, `__dfsan_retval_origin_tls`.
- Memory taint propagation uses shadow/origin address computation (`getShadowOffset`, `getShadowAddress`, `getShadowOriginAddress`), optimized fast paths for common load sizes, and callbacks for harder origin cases.
- Per-instruction logic is explicit for loads/stores, atomics/libatomic calls, selects, GEP, aggregates, memintrinsics, calls/returns, PHIs, and conditionals.

Integration role:
- This is a whole-module instrumentation pass (`DataFlowSanitizerPass::run(Module&, ...)`) that rewrites function ABIs, injects runtime dependencies, and invalidates `GlobalsAA`.
- It sits late enough to see lowered IR/control flow, but before codegen so runtime-visible ABI changes and added helpers remain legal.

Risks / sharp edges visible here:
- Strong platform assumptions: Linux-only, specific virtual address layouts, fixed TLS sizes, and comments saying some constants must stay in sync with runtime `dfsan.cpp`.
- ABI mismatch handling is complex; wrappers, aliases, extern-weak checks, varargs, musttail calls, and invoke/custom wrapper interactions are all delicate.
- Overflow behavior is intentionally lossy: oversized arg/retval TLS payloads silently degrade to zero shadow/origin.
- Some atomic support is conservative or lossy. RMW/CAS zero out shadows to avoid races; libatomic exchange/compare-exchange comments explicitly admit possible false positives/negatives because shadow/origin operations are not atomic.
- Origin tracking has multiple modes and heuristics (`useCallbackLoadLabelAndOrigin`, thresholded `__dfsan_maybe_store_origin` fallback), so accuracy/perf tradeoffs are embedded in the IR rewrite.
- `ClDebugNonzeroLabels` performs a second CFG-splitting phase after main instrumentation, which complicates dominance/caching behavior.
- `getShadowTy` collapses most non-aggregate types to the primitive shadow type; understanding aggregate expansion/collapse is necessary to follow correctness.

Study notes:
- Read in this order: `runImpl()`, `initializeModule()/initializeRuntimeFunctions()`, `DFSanFunction` shadow/origin helpers, then `DFSanVisitor` instruction handlers.
- The conceptual model is: every value has a shadow label, optionally an origin; memory has parallel shadow/origin regions; function boundaries use TLS unless native ABI wrappers intervene.
- The main reusable patterns are `collapseToPrimitiveShadow`/`expandFromPrimitiveShadow`, `combineShadows`, `combineOrigins`, and the load/store helpers; most visitor methods are thin specializations of those primitives.
- For call handling, distinguish three cases: direct instrumented ABI calls, wrapped uninstrumented/native ABI calls, and custom wrappers with appended shadow/origin arguments.
