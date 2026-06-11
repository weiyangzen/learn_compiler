# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyLibCalls.cpp

Source group: `group-006696-59cd6e3be45c`
Grouped report: `Docs/researches/groups/group-006696-59cd6e3be45c_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyLibCalls.cpp`
- **Purpose:** Central libcall simplification engine for LLVM IR. It recognizes known libc/libm/fortified calls and rewrites them into constants, intrinsics, cheaper libcalls, or direct IR sequences.
- **Top-level structure:** `LibCallSimplifier::optimizeCall` dispatches by intrinsic first, fortified calls second, then `TargetLibraryInfo` `LibFunc` classification. `FortifiedLibCallSimplifier` separately lowers `_chk` variants when object-size checks are provably redundant.
- **Important configuration knobs:**
  - `EnableUnsafeFPShrink`: permits double-to-float libcall shrinking.
  - `OptimizeHotColdNew`, `OptimizeExistingHotColdNew`, `OptimizeNoBuiltinHotColdNew`: govern memprof-driven operator `new` rewriting.
  - `ColdNewHintValue`, `NotColdNewHintValue`, `HotNewHintValue`, `AmbiguousNewHintValue`: 8-bit hot/cold hint payloads validated by `HotColdHintParser`.
- **Major string/memory optimizations:**
  - Constant/string-shape folding for `strcat`, `strncat`, `strchr`, `strrchr`, `strcmp`, `strncmp`, `strlen`, `strnlen`, `strstr`, `strspn`, `strcspn`, `memchr`, `memrchr`, `memcmp`, `memcpy`, `memmove`, `memset`, `memccpy`, `mempcpy`, `bcopy`, etc.
  - Many transforms lower to LLVM memory intrinsics or sibling libcalls via helpers like `emitMemCpy`, `emitMemCmp`, `emitStrLen`, `emitPutS`.
  - Attribute refinement is a major theme: `annotateNonNullNoUndefBasedOnAccess`, `annotateDereferenceableBytes`, and `annotateNonNullAndDereferenceable` push argument facts back onto call sites.
- **Math/libm optimizations:**
  - Rewrites libcalls to intrinsics (`fabs`, `sqrt`, `exp2`, `ceil`, `floor`, `round`, `minnum`, etc.) when semantics allow.
  - Algebraic transforms include `pow -> powi/exp/exp2/ldexp/sqrt`, `sqrt(exp(x))` merging, `log(pow(...))` / `log(exp(...))` folding, `fmod -> frem`, trig inversion pairs, and `cabs` decomposition.
  - Fast-math flags and errno/exception behavior are explicitly checked; many folds require `doesNotAccessMemory()`, `isFast()`, `hasApproxFunc()`, or no-NaN/no-inf knowledge.
- **Integer / parsing / IO optimizations:**
  - `ffs`, `fls`, `abs`, `isdigit`, `isascii`, `toascii`, `atoi`, `strtol` family become direct IR or constants.
  - `printf`/`sprintf`/`snprintf`/`fprintf` families fold trivial formats to `putchar`, `puts`, `fputs`, `fwrite`, `memcpy`, or specialized integer-only variants like `iprintf`/`siprintf`.
  - Error-reporting calls are marked `cold` using `optimizeErrorReporting`.
- **Fortified path:** `_chk` wrappers are lowered when `isFortifiedCallFoldable` proves the check is unnecessary, either because object size is unknown (`-1`), equal to the requested size, or large enough for a constant/known string length. This covers `memcpy_chk`, `strcpy_chk`, `snprintf_chk`, `vsprintf_chk`, and related APIs.
- **Dependencies:** Uses `TargetLibraryInfo` as the semantic catalog, `BuildLibCalls` emission helpers for replacement calls, `ValueTracking`/`KnownBits`/`KnownFPClass` for safety proofs, `DataLayout` for size/alignment legality, and `OptimizationRemarkEmitter` for some explanatory remarks.
- **Integration role:** This is shared transformation infrastructure used by InstCombine and other canonicalization passes to reduce libcalls into better IR or more optimizable library forms without requiring CFG rewrites.
- **Risks / subtle points:**
  - Many transforms preserve behavior only under precise conditions around `errno`, trapping/FP exceptions, signed zero, infinities, NaNs, and calling conventions.
  - `copyFlags`/`mergeAttributesAndFlags` are critical: replacements must preserve tail-call style and sanitize attribute/type mismatches.
  - Some pointer-returning comparisons intentionally materialize boolean results with `inttoptr`; these are safe only because the original uses are restricted to equality/null tests.
  - The file deliberately refuses some profitable transforms under size optimization or when return values are used, because libcalls and replacements have different result contracts.
- **Study notes:** Best read by dispatcher category: string/memory, floating-point, integer/stdio, then fortified. The recurring pattern is “prove semantic preconditions, emit a simpler primitive, and reattach attributes/flags safely.”
