# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp

Source group: `group-006666-6b9e9613a8ba`
Grouped report: `Docs/researches/groups/group-006666-6b9e9613a8ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp`
Purpose: module/function instrumentation pass for HWASan. It tags pointers/memory, inserts access checks, handles stack/global tagging, and wires runtime support for userspace and kernel modes.

Important symbols/configuration:
- Many `cl::opt` flags control policy: `ClInstrumentWithCalls`, `ClInstrumentReads/Writes/Atomics`, `ClInstrumentStack`, `ClUseAfterScope`, `ClGlobals`, `ClUseShortGranules`, `ClInlineAllChecks`, `ClInlineFastPathChecks`, `ClUsePageAliases`, `ClEnableKhwasan`, `ClMatchAllTag`, `ClRecordStackHistory`.
- `HWAddressSanitizer` is the main stateful engine; `sanitizeFunction()` performs per-function rewriting.
- `ShadowMapping` abstracts shadow address computation for fixed/global/ifunc/tls layouts.
- Access checking paths: `insertShadowTagCheck`, `instrumentMemAccessOutline`, `instrumentMemAccessInline`, `instrumentMemIntrinsic`.
- Stack/global handling: `instrumentStack`, `tagAlloca`, `instrumentGlobal`, `instrumentGlobals`, `instrumentPersonalityFunctions`.

Dependencies/integration:
- Consumes analyses from the new PM: `StackSafetyGlobalAnalysis`, `OptimizationRemarkEmitter`, `DominatorTree`, `PostDominatorTree`, `LoopAnalysis`, `TargetLibraryAnalysis`, `ProfileSummaryAnalysis`.
- Uses `memtag` utilities for stack frame metadata, FP/PC access, Android TLS slot handling, lifetime analysis, and debug annotation.
- Emits/uses runtime hooks such as `__hwasan_init`, `__hwasan_tag_memory`, `__hwasan_generate_tag`, `__hwasan_add_frame_record`, `__hwasan_handle_vfork`, `__hwasan_personality_wrapper`, memory-access callbacks, and shadow globals/TLS symbols.
- Creates `.note.hwasan.globals` and `hwasan_globals` metadata so runtime or loader can discover tagged globals.

Risks:
- Behavior is highly target/ABI specific: x86_64, AArch64, RISCV64, Android, ELF, kernel mode, and page-alias mode all diverge.
- Inline failure paths use arch-specific trap asm (`int3`, `brk`, `ebreak`); unsupported architectures fatal.
- `ShadowBase`, `StackBaseTag`, and `CachedFP` are mutable pass state reset after each function; correctness depends on `sanitizeFunction()` fully resetting them.
- Global instrumentation changes symbol layout, alignment, padding, aliasing, and `UnnamedAddr`; code explicitly warns about custom sections and ICF interactions.
- Use-after-scope precision depends on lifetime structure and postdominator reasoning; fallback paths retag more conservatively and may cost more.

Study notes:
- The main fast path is pointer-tag vs shadow-tag compare; short-granule mode adds extra inline checks on the final byte/granule.
- `initializeModule()` is the configuration nexus: it computes tagging policy, runtime assumptions, mapping mode, and whether globals/personality functions are enabled.
- `selectiveInstrumentationShouldSkip()` mixes profile-hotness and random sampling to suppress instrumentation on some functions.
- `createHwasanNote()` is important for DSO correctness; it avoids constructor-order problems for global tagging.
