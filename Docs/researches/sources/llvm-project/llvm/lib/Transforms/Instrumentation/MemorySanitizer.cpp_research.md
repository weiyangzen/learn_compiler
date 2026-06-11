# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp/chunk-2a1ef2d68c29-00001-of-00002_research.md` |
| 2 | 262144-376944 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp/chunk-2a1ef2d68c29-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2a1ef2d68c29-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`

This chunk is the first half of LLVM’s MemorySanitizer instrumentation pass implementation. It defines MSan/KMSAN module setup, runtime API declarations, shadow/origin memory mapping, and much of the per-instruction IR visitor that propagates shadow values and inserts checks for uninitialized reads.

Purpose: instrument LLVM IR so every application value has a corresponding “shadow” value, where zero means initialized and nonzero means poisoned/uninitialized. With origin tracking enabled, a parallel origin map records where poisoned data came from. Userspace MSan uses direct shadow/origin address mapping and TLS globals; KMSAN uses runtime metadata callbacks and per-task state.

Important symbols and configuration:
- `MemorySanitizerOptions` derives effective options from pass options and hidden `cl::opt`s such as `msan-track-origins`, `msan-keep-going`, `msan-kernel`, `msan-poison-stack`, `msan-check-access-address`, and intrinsic precision flags.
- `MemorySanitizerPass::run` skips already-instrumented modules, inserts the userspace ctor, then creates a fresh `MemorySanitizer` per function and calls `sanitizeFunction`.
- `MemorySanitizer` owns module-level state: target triple, pointer/origin types, runtime callbacks, TLS globals, KMSAN metadata functions, and `MemoryMapParams`.
- `MemorySanitizerVisitor` is the main function-level `InstVisitor`; it maintains `ShadowMap`, `OriginMap`, PHI fixups, delayed store/check lists, stack allocation tracking, and a platform-specific `VarArgHelper`.
- Constants like `kParamTLSSize`, `kRetvalTLSSize`, `kOriginSize`, `kMinOriginAlignment`, and `kNumberOfAccessSizes` encode ABI/runtime assumptions.
- `MemoryMapParams` tables define userspace shadow/origin mappings for Linux, FreeBSD, and NetBSD across visible architectures including x86, x86_64, mips64, ppc64, s390x, aarch64, loongarch64, and hexagon.

Dependencies are deeply LLVM-internal: IR construction and mutation via `IRBuilder`, `InstVisitor`, `BasicBlockUtils`, `ModuleUtils`, `TargetLibraryInfo`, `DataLayout`, `Triple`, LLVM intrinsic IDs, debug counters, metadata, attributes, and sanitizer utility helpers. Runtime integration depends on declared symbols such as `__msan_init`, `__msan_warning*`, `__msan_retval_tls`, `__msan_param_tls`, `__msan_memcpy`, `__msan_memmove`, `__msan_memset`, `__msan_chain_origin`, `__msan_set_origin`, and KMSAN-specific `__msan_metadata_ptr_for_*` and `__msan_get_context_state`.

Integration role: this pass sits in LLVM’s instrumentation pipeline and rewrites IR before later optimization/codegen. It inserts module constructors for userspace, declares runtime APIs, invalidates `GlobalsAA`, instruments loads/stores/atomics/calls/intrinsics, and translates application addresses to shadow/origin addresses. It also contains extensive target-intrinsic handling, especially for x86 SIMD/AVX/AVX512 and AArch64 NEON, so sanitizer semantics survive vectorized and target-specific IR.

Important implementation details:
- Userspace shadow address calculation is `Offset = (Addr & ~AndMask) ^ XorMask`, then `Shadow = ShadowBase + Offset`; origins use `OriginBase + Offset`, aligned to 4 bytes.
- KMSAN avoids direct mapping and asks runtime callbacks for shadow/origin pointers. SystemZ receives metadata pairs through a hidden return parameter.
- Loads immediately load shadow/origin after the app load; stores are queued and materialized later to avoid CFG complications.
- Atomic stores write clean shadow before the application store, and atomic loads acquire shadow after the application load. CAS/RMW are approximated as clean-result operations.
- Checks are delayed in `InstrumentationList`, grouped by original instruction, optionally combined when origin tracking is off, and emitted either inline or through runtime callbacks after a threshold.
- Shadow type mirrors integer/vector layout where possible; aggregates get aggregate shadow types; scalarization helpers collapse aggregate/vector shadows for checks.
- Origin propagation selects the origin of a dirty operand, generally preferring the rightmost dirty argument.
- Stack poisoning is coordinated through allocas and lifetime intrinsics, with runtime stack-origin helpers available for userspace and poison/unpoison alloca helpers for KMSAN.
- Many intrinsics receive precise or approximate shadow models: bitwise ops, comparisons, shifts, vector reductions, masked loads/stores/gather/scatter, x86 pack/dot-product/permute/convert intrinsics, and AArch64 NEON load/store/matrix operations.

Risks and caveats visible in the code:
- Scalable vectors are explicitly not fully supported; scalable non-vector types are skipped in checks.
- Several handlers are documented approximations and may produce false negatives or imprecise origins, especially vector dot products, saturated conversions, GF affine transforms, masked/vector origin stores, and inline assembly.
- Memory map constants must match runtime expectations; custom map options can override them but malformed combinations would affect ABI-level correctness.
- TLS buffer sizes are fixed at 800 bytes and arguments beyond the tracked range fall back to clean shadow, which can hide issues.
- Intrinsic handling is large and fragile: new LLVM intrinsics or changed signatures can silently fall into heuristic or strict paths.
- Some instrumentation choices are performance-sensitive, including switch precision, eager checks, inline-vs-callback threshold, origin painting, and lifetime poisoning.

Study notes:
- Start with `MemorySanitizerPass::run`, then `MemorySanitizer::initializeModule`, then `MemorySanitizerVisitor::runOnFunction` to understand control flow.
- Track the lifecycle of a value through `getShadow`, `setShadow`, `getOrigin`, `setOrigin`, and `insertCheckShadow`.
- For memory operations, compare `visitLoadInst`, `visitStoreInst`, `materializeStores`, and `getShadowOriginPtr*`.
- For ABI/runtime understanding, study `createUserspaceApi`, `createKernelApi`, and `insertKmsanPrologue`.
- For sanitizer precision, focus on specialized handlers like `propagateEqualityComparison`, `handleRelationalComparisonExact`, `handleBitwiseAnd`, `visitOr`, and target intrinsic handlers.

### Chunk 2: `chunk-2a1ef2d68c29-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`

This chunk is the later instrumentation logic for LLVM MemorySanitizer’s function visitor. It propagates MSan shadow/origin through target intrinsics, calls, returns, allocas, inline asm, selects, aggregate ops, and ABI-specific varargs lowering.

Important symbols and behavior:
- `maybeHandleX86SIMDIntrinsic()` handles many AVX512/AVX10/FP16/GFNI intrinsics by applying equivalent operations to shadow values or by generic masked-FP handlers.
- `maybeHandleArmSIMDIntrinsic()` handles AArch64 NEON shifts, pairwise ops, conversions, reductions, loads/stores, table ops, multiply/matrix/dot-product, and comparisons.
- `visitIntrinsicInst()` dispatches cross-platform, x86 SIMD, Arm SIMD, unknown intrinsic, then falls back to strict `visitInstruction()`.
- `visitCallBase()` is central call instrumentation:
  - special-cases inline asm;
  - special-cases `LibFunc_atomic_load` and `LibFunc_atomic_store`;
  - removes `memory` and `speculatable` function attributes before instrumentation;
  - propagates argument shadow through TLS unless eager `noundef` checks apply;
  - instruments variadic calls through `VAHelper`;
  - retrieves return shadow/origin from retval TLS unless `noundef` eager checks or `musttail` apply.
- `visitReturnInst()` stores return shadow/origin to retval TLS, or checks eagerly for `noundef`/`main`.
- `visitAllocaInst()` records allocas for later poisoning; `instrumentAlloca()`, `poisonAllocaUserspace()`, and `poisonAllocaKmsan()` implement stack poisoning paths.
- `handleSelectLikeInst()` models shadow for `select`: poisoned condition means result poison depends on both arm shadows and differing data bits; origins choose condition origin or selected-arm origin.
- `visitInstruction()` is the conservative fallback: check all sized operands, then mark result clean.

The vararg subsystem is a major ABI integration point:
- `VarArgHelperBase` provides TLS address helpers, `va_start`/`va_copy` list tracking, and `va_list` tag unpoisoning.
- ABI-specific helpers encode caller-side vararg shadows into `__msan_va_arg_tls`-style layouts, then copy them into target `va_list` save/overflow areas during `finalizeInstrumentation()`.
- Implementations visible here cover:
  - `VarArgAMD64Helper`
  - `VarArgAArch64Helper`
  - `VarArgPowerPC64Helper`
  - `VarArgPowerPC32Helper`
  - `VarArgSystemZHelper`
  - `VarArgI386Helper`
  - `VarArgGenericHelper` for ARM32, MIPS, RISCV, LoongArch64, Hexagon
  - `VarArgNoOpHelper`
- `CreateVarArgHelper()` selects helpers from `Triple`.
- `MemorySanitizer::sanitizeFunction()` skips MSan ctor and disabled functions, removes memory/speculatable attrs, creates `MemorySanitizerVisitor`, and runs function instrumentation.

Dependencies visible in this chunk:
- LLVM IR APIs: `IRBuilder`, `NextNodeIRBuilder`, `IntrinsicInst`, `CallBase`, `CallInst`, `InvokeInst`, `InlineAsm`, `DataLayout`, `Triple`, `AttributeMask`, `TargetLibraryInfo`, `LibFunc`.
- MSan pass state/runtime hooks: TLS pointers, shadow/origin helpers, runtime calls such as stack poisoning, origin setting, asm store instrumentation, retval/param/vararg TLS.
- Target ABI knowledge is embedded directly through constants and layout comments for AMD64, AArch64, PowerPC, SystemZ, i386, and generic targets.

Risks and limitations called out by the code:
- Several intrinsic handlers are approximate or incomplete:
  - AVX512 saturated down-converts are approximated with truncation.
  - Some 3-operand reciprocal/rndscale/scalef scalar variants are not handled.
  - AArch64 bfloat conversions are TODO.
  - Some min/max handlers note possible precision improvements.
- Vararg support is ABI-sensitive and approximate in places; comments note rough argument classification, frontend-lowered `va_arg` complications, and possible false positives on unsupported/no-op targets.
- `visitCallBase()` has conservative invoke handling where retval shadow may be marked clean if normal destination has multiple predecessors.
- Inline asm handling only covers visible constraints; hidden side effects are explicitly not modeled.
- SystemZ overflow handling notes it may not know real overflow size beyond `kParamTLSSize`.

Study notes:
- This file chunk is best read as MSan’s “edge handling” layer: it maps LLVM IR operations and target ABI conventions into shadow/origin propagation.
- Intrinsic handlers generally either apply the same intrinsic to shadow, OR input shadows, reduce shadows, or explicitly clean result shadow.
- Call/return instrumentation depends heavily on TLS conventions between caller and callee.
- Varargs are the most ABI-heavy part: each helper reconstructs where the frontend/lowering expects argument values and mirrors shadow bytes into corresponding memory.
