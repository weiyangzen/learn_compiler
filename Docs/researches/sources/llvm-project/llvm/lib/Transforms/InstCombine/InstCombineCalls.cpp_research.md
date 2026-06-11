# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCalls.cpp

Source group: `group-006656-27622d6eca4c`
Grouped report: `Docs/researches/groups/group-006656-27622d6eca4c_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCalls.cpp`
- **Purpose:** Implements InstCombine’s call-site simplification layer: `visitCallInst`, `visitInvokeInst`, `visitCallBrInst`, `visitCallBase`, and `visitFenceInst`. The file is primarily a large collection of intrinsic-specific canonicalizations/folds plus generic call cleanup, attribute inference, and libcall simplification.

- **Important symbols/configuration:**
  - `STATISTIC(NumSimplified, ...)`: counts successful library-call simplifications.
  - `cl::opt<unsigned> GuardWideningWindow`: tunes how far `experimental_guard` widening scans forward.
  - Memory helpers: `SimplifyAnyMemTransfer`, `SimplifyAnyMemSet`, `hasUndefSource`.
  - Intrinsic fold helpers: `foldCttzCtlz`, `foldCtpop`, `foldIntrinsicIsFPClass`, `simplifyMaskedLoad/Store/Gather/Scatter`, `simplifyInvariantGroupIntrinsic`, `simplifyNeonTbl`, `foldNeonShift`, multiple min/max reassociation/factorization helpers, overflow helpers (`foldIntrinsicWithOverflowCommon`, `createOverflowTuple`), reduction helpers, pointer-auth helpers, trampoline helpers.
  - Call/callee transforms: `tryOptimizeCall`, `transformConstExprCastCall`, `transformCallThroughTrampoline`, `foldPtrAuthIntrinsicCallee`, `foldPtrAuthConstantCallee`.
  - Allocation annotation: `annotateAnyAllocSite` infers dereferenceable/alignment attrs from allocator-like calls.

- **Dependencies visible here:**
  - Heavy use of LLVM analyses and context: `AA`, `AC`, `DT`, `DL`, `TLI`, `DC`, `BFI`, `PSI`, known-bits / known-fp-class queries, dominance/assume reasoning.
  - Core IR utilities: `IRBuilder`, `PatternMatch`, metadata/attributes APIs, intrinsic declarations, statepoint/ptrauth/vector/fp helpers.
  - `LibCallSimplifier` is the main external simplifier for non-intrinsic calls; this file wraps it and handles post-rewrite cleanup.

- **Integration role:**
  - This is a central InstCombine entrypoint for anything call-like. It normalizes intrinsic idioms into simpler IR (`load/store`, `fcmp`, `select`, `shuffle`, scalar ops, direct calls), enriches attributes/metadata, removes dead or UB-triggering calls, and hands off target-specific cases via `targetInstCombineIntrinsic`.
  - It also bridges generic InstCombine infrastructure with call-sensitive facilities: worklist management, assumption cache updates, operand bundle canonicalization, GC statepoint cleanup, and call signature rewriting.

- **Notable behavior patterns:**
  - Many memory intrinsic transforms rewrite to equivalent scalar IR, often by setting length to zero first so the intrinsic is removed on a later iteration.
  - Several folds rely on one-use checks to avoid code growth or preserve profitability.
  - Strict-FP, atomic alignment/order, volatile, operand bundle, and calling-convention cases are explicitly guarded.
  - Min/max, count-bits, funnel-shift, reduction, ptrauth, NEON, statepoint, and vector-insert/extract handling are all in this file; the switch in `visitCallInst` is the main map of supported intrinsic families.

- **Risks / subtle points:**
  - **Poison/undef semantics:** there are explicit comments acknowledging temporary compromises, e.g. `memset` with `undef` and poison-related correctness.
  - **Metadata/attribute preservation:** many rewrites copy or reconstruct metadata/attrs; missing one can silently degrade debug info, AA precision, or sanitizer behavior.
  - **FP semantics:** folds are gated on strictness flags, denormal mode, and FMF; incorrect widening here would be semantically visible.
  - **Call rewriting correctness:** `transformConstExprCastCall` and trampoline/ptrauth rewrites must preserve ABI, tail-call constraints, operand bundles, and invoke/callbr CFG constraints.
  - **Target-specific assumptions:** some folds encode backend/cost expectations (for example `fshr` canonicalized to `fshl`, NEON lowering choices, atomic memop restrictions).

- **Study notes:**
  - Read top-down as: small reusable fold helpers first, then the large `visitCallInst` intrinsic switch, then generic `visitCallBase` and call-signature transforms.
  - The file’s recurring pattern is: prove a semantic precondition with known-bits/range/dominance info, build replacement IR with `Builder`, then either mutate operands, RAUW uses, or erase the old instruction.
  - For future navigation, the most structurally important functions are `visitCallInst`, `visitCallBase`, `tryOptimizeCall`, and `transformConstExprCastCall`; most other helpers exist to keep that switch manageable.
