# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp`
Purpose: core LLVM AddressSanitizer instrumentation pass for module- and function-level IR rewriting. The visible code covers shadow-memory mapping selection, runtime callback declaration, per-access instrumentation, stack/global poisoning scaffolding, and pass entrypoints.

Important symbols/configuration:
- Target shadow mapping is centralized in `ShadowMapping` and `getShadowMapping()`, with many target/OS-specific constants such as `kDefaultShadowScale`, `kDynamicShadowSentinel`, and per-platform offsets. `memToShadow()` applies the mapping as `(addr >> scale) +/| offset`.
- Many hidden `cl::opt` flags control behavior: access instrumentation (`asan-instrument-reads/writes/atomics/byval`), shadow mode (`asan-force-dynamic-shadow`, `asan-with-ifunc`), stack/global handling (`asan-stack`, `asan-globals`, `asan-use-after-scope`, `asan-use-after-return`, `asan-redzone-byval-args`), optimization heuristics (`asan-opt-*`), and target ABI details (`asan-constructor-kind`, destructor override, globals GC/comdat/private alias/ODR indicator).
- `AddressSanitizerPass::run()` skips already-instrumented modules via `nosanitize_address`, walks functions, then runs `ModuleAddressSanitizer`.
- `ASanAccessInfo` packs access kind/size/kernel mode for intrinsic-based callback lowering.
- `RuntimeCallInserter` is an EH-aware helper that tracks inserted runtime calls and retrofits `funclet` operand bundles for scoped EH personalities.

Dependencies/integration role:
- Deeply integrated with LLVM IR, analysis, and transform utilities: `TargetLibraryInfo`, `TargetTransformInfo`, `StackSafetyGlobalAnalysis`, `ObjectSizeOffsetVisitor`, EH personality helpers, `ASanStackFrameLayout`, `ModuleUtils`, `PromoteMemToReg`, etc.
- Runtime ABI is encoded by string constants such as `__asan_report_*`, `__asan_*globals`, `__asan_init`, `__sanitizer_ptr_cmp/sub`, stack malloc/free names, and shadow globals.
- Module-level code rewrites globals with redzones and emits ctor/dtor registration paths specialized for ELF/COFF/Mach-O.
- Function-level code instruments ordinary loads/stores, atomics, masked/vp vector memory ops, mem intrinsics, pointer compare/sub, and stack allocas.

Risks:
- File explicitly does not handle scalable vectors fully; stack allocas with scalable vector content are skipped.
- Large platform matrix means shadow-offset mistakes or constructor/section policy mistakes would be target-specific and subtle.
- Attribute invalidation is nontrivial: `removeASanIncompatibleFnAttributes()` widens memory effects and removes `writeonly`/assumptions to avoid later unsound optimization.
- AMDGPU, Windows EH, `localescape`, `returns_twice`, inline asm, and dynamic shadow rematerialization each have dedicated special cases; regressions likely cluster there.
- `instrumentFunction()` has multiple skip paths (`Naked`, `DisableSanitizerInstrumentation`, `AvailableExternally`, presplit coroutines, debug-function filter), so frontends/pipelines must set attributes consistently.

Study notes:
- Read in layers: `getShadowMapping()` -> `initializeCallbacks()` -> `instrumentFunction()` -> `instrumentMop()`/`instrumentAddress()` -> `FunctionStackPoisoner`.
- The main optimization idea is to avoid checks when object-size analysis proves accesses safe (`isSafeAccess`) and to coalesce repeated temp instrumentation within a basic block.
- Stack poisoning logic is elaborate because it rewrites allocas into a synthetic frame layout, emits metadata into left redzones, handles fake stack for use-after-return, and synchronizes lifetime intrinsics with shadow updates.
- Global instrumentation rewrites each global into `{payload, right-redzone}` plus metadata records, then registers those records with the runtime in a format that varies by object format.
