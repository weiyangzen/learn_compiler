# Research: sources/valgrind/memcheck/mc_translate.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8c0398b37cd6_0001: lines 1-7510
- chunk_c65b07d3c036_0002: lines 7511-9187

## Synthesized Findings

### chunk_8c0398b37cd6_0001 lines 1-7510

# Chunk Research: chunk_8c0398b37cd6_0001

Source path: `sources/valgrind/memcheck/mc_translate.c`
Line range: 1-7510

## Scope

This chunk covers the opening and majority of Memcheck's IR translation/instrumentation engine. It defines the local instrumentation environment, V-bit shadow temporary management, primitive V-bit algebra, expression-to-V-bit translation for most IR expression forms, shadowing of guest state and memory operations, dirty helper propagation, ABI stack-uninitialisation hints, atomic CAS and LL/SC handling, guarded load/store handling, and the beginning of origin tracking. The chunk ends inside `schemeE`, so the origin-expression translator is only partially visible.

## Primary APIs And Entry Points In This Chunk

### Instrumentation State And Detail Selection

`DetailLevel`, `DetailLevelByOp`, `DetailLevelByOp__set_all`, `DetailLevelByOp__check_sanity`, and `DetailLevelByOp__count` describe how selected operations are instrumented when both cheap and expensive definedness propagation exist. The detailed knobs in this chunk cover `Add32`, `Add64`, `Sub32`, `Sub64`, and equality/inequality comparisons at 64/32/16/8 bits. `DLauto` is allowed for add/sub, where `tmpHowUsed` can decide per instance, but comparison detail levels are constrained to cheap or expensive.

`MCEnv` is the central per-superblock instrumentation state. It carries the output `IRSB`, tracing flag, `tmpMap`, detail-level configuration, `tmpHowUsed`, guest layout, and host word type. Most APIs in this chunk accept `MCEnv*` and append generated IR through it.

`TempMapEnt` and `TempKind` classify temporaries as original (`Orig`), V shadow (`VSh`), or origin shadow (`BSh`). `newTemp`, `findShadowTmpV`, `newShadowTmpV`, and later `findShadowTmpB` are the allocation and rebinding APIs for shadow temporaries.

### IR Construction Helpers

`stmt`, `assign`, `assignNew`, and local macros such as `binop`, `unop`, `mkU32`, `mkU64`, and `mkexpr` are the common IR construction surface. `assignNew` both creates a typed temp and emits a write, while preserving whether the new temp is original-like (`C`), V shadow (`V`), or origin shadow (`B`).

`shadowTypeV` maps original IR types to integer/vector shadow types of equal size. Floating and decimal types map to integer shadow carriers; vectors remain vector shadow carriers. `definedOfType` creates all-defined V-bit constants, where zero means defined.

### V-Bit Algebra

The primitive V-bit combinators are central to the file:

`mkDifD*` implements "defined if either input is defined" as bitwise AND of V bits, because zero means defined.

`mkUifU*` implements "undefined if either input is undefined" as bitwise OR of V bits. `mkUifU` dispatches by shadow type, including `I128`, `V128`, and `V256`.

`mkLeft*` propagates undefinedness through add/sub/mul-style carry chains cheaply by smearing V bits leftward with VEX `Left` operations. `mkRight32` and `mkRight64` are used for count-leading-zeroes improvers.

`mkImproveAND*`, `mkImproveOR*`, `mkWithConstAND*`, and `mkWithConstOR*` are precision improvements for bitwise AND/OR, including constant-specific simplifications. They use original data bits to identify output bits forced defined by a known zero in AND or a known one in OR.

`mkPCastTo` pessimises an arbitrary V-bit vector to all-zero or all-one output: if any input bit is undefined, all result bits are undefined. It has fast paths for common scalar/vector widening cases, and a slower collapse-to-one-bit then widen path. `mkPCastXXtoXXlsb` keeps only the pessimised result in the least-significant bit of an otherwise defined output.

`mkOCastAt` is the optimistic counterpart used by exact comparison logic: if any bit is known defined, the whole result becomes defined.

### Expensive Precision Helpers

`expensiveCmpEQorNE` implements more precise equality/inequality definedness. Instead of only pessimising `x# | y#`, it detects cases where at least one pair of corresponding, defined data bits differs, making EQ/NE's result known.

`expensiveCmpGT` handles V128 lane-wise signed/unsigned greater-than comparisons. It computes min/max possible values for each operand under unknown bits, with special MSB flipping for signed comparisons.

`doCmpORD` covers PowerPC-style ordered compare operations, including special signed compare-against-zero handling where the less-than bit can be derived from the sign bit's definedness.

`expensiveAddSub` computes precise carry-chain definedness for 32-bit and 64-bit add/sub by constructing min/max possible operands and comparing possible results.

`expensiveCountTrailingZeroes` and `expensiveCountLeadingZeroes` mask out input bits that cannot affect CTZ/CLZ results before pessimising.

### Undefined-Use Reporting

`complainIfUndefined` is the central check-and-complain emitter for original atoms. It:

- Skips V-bit tests at `MC_(clo_mc_level) == 1`.
- Converts the original atom to V bits with `expr2vbits`.
- PCasts those V bits to an I1 condition, where true means "some bit undefined".
- Optionally obtains origin information through `schemeE` at level 3.
- Emits an `IRDirty` call to the appropriate `MC_(helperc_value_check*_fail_*)` helper.
- Optionally combines the helper guard with a caller-provided guard.
- Marks the checked temp as defined afterward by rebinding its V shadow temp, either unconditionally or through an ITE if guarded.

This function is used for branch conditions, memory addresses, indexed register accesses, guarded load/store guards, and several IR operations whose index/shift/steering operands must be defined.

### Guest State Shadowing

`isAlwaysDefd` checks the guest layout's always-defined register ranges. It treats partial overlap as an internal error.

`do_shadow_PUT` writes V bits to the guest state's shadow area at `offset + total_sizeB`, unless the target range is always-defined. Guarded PUTs retain the old shadow value if the guard is false.

`do_shadow_PUTI` clones indexed guest-state writes into the shadow register array and checks the index with `complainIfUndefined`.

`shadow_GET` and `shadow_GETI` fetch V bits from the shadow guest state or return all-defined constants for always-defined ranges. `shadow_GETI` also checks the index for definedness.

### Expression-To-V-Bit Translation

`expr2vbits` is the main expression API. It dispatches by `IRExpr` tag:

- `Iex_Get` and `Iex_GetI` read shadow guest state.
- `Iex_RdTmp` reads the current V shadow tmp.
- `Iex_Const` returns all-defined bits.
- `Iex_Qop`, `Iex_Triop`, `Iex_Binop`, and `Iex_Unop` dispatch to large operation-specific handlers.
- `Iex_Load` emits shadow memory loads and address checks.
- `Iex_CCall` uses `mkLazyN`.
- `Iex_ITE` uses `expr2vbits_ITE`.

`expr2vbits_Qop` handles four-argument operations such as fused FP multiply-add/subtract, V256 assembly, and rotate helpers through lazy propagation or self-shadowing data steering.

`expr2vbits_Triop` handles FP operations with rounding modes, slice/set-element operations, vector FP operations, `Perm8x16x2`, and related packed conversion cases. Index/steering operands are explicitly checked when they select lanes or control data movement.

`expr2vbits_Binop` is the largest visible dispatch. It covers scalar arithmetic, comparison, shifts, bitwise operations, vector integer/FP operations for 32/64/128/256-bit vector widths, narrowing/widening, data steering, permutation, saturated narrowing/shift/narrow patterns, decimal and BCD operations, SHA-like operations, scalar FP conversions, division/modulo, multiplication-wide operations, and CAS comparison primops. Its control flow repeatedly maps broad classes of VEX `IROp`s to helper schemes:

- Lane-wise vector arithmetic usually UifUs inputs and PCasts per lane.
- Data steering usually applies the same steering op to V bits.
- Scalar add/sub can choose cheap `mkLeft*` propagation or `expensiveAddSub`.
- Equality can choose cheap PCast or `expensiveCmpEQorNE`.
- Scalar shifts use `scalarShift`.
- AND/OR have a shared `do_And_Or` block that uses constant fast paths and data-bit improvers.
- CAS comparison ops are treated as defined by design.

`expr2vbits_Unop` handles unary scalar/vector conversions, reinterpretations, narrow/widen operations, FP/vector unary operations, CLZ/CTZ/popcount, self-shadowing operations, and several explicitly noted approximate/FIXME cases. It also contains comments that the widening-op handling must remain consistent with `do_shadow_LoadG`.

`expr2vbits_Load_WRK`, `expr2vbits_Load`, `expr2vbits_Load_guarded_General`, and `expr2vbits_Load_guarded_Simple` implement shadow memory loads. They check address definedness, call `MC_(helperc_LOADV*)` helpers that also check addressability, handle endianness and V128/V256 out-parameter returns, and repair guarded false cases with ITEs.

`expr2vbits_ITE` steers V bits through the original condition and ORs in a PCast of the condition's V bits, so an undefined condition poisons the selected result.

### Statement-Level Shadowing

`zwidenToHostWord` prepares small V-bit values for helper calls that expect host-sized words.

`do_shadow_Store` checks store address definedness, selects the right `MC_(helperc_STOREV*)` helper, and writes V bits into shadow memory. It handles scalar sizes, I128/V128 as two 64-bit stores, V256 as four 64-bit stores, endianness, guards, and the level-1 mode where stored V bits are forced all-defined to aid optimization.

`do_shadow_Dirty` performs pessimistic propagation through dirty helper calls. It combines unmasked helper args, read/modified guest-state ranges, and read/modified memory ranges into one 32-bit summary V value, then PCasts that summary back out to the dirty tmp, written/modified guest state, and written/modified memory. It respects helper `mcx_mask`, dirty guards, guest layout always-defined ranges, and memory effect annotations.

`do_AbiHint` emits stack uninitialisation helpers. With origin tracking it calls `_w_o`; otherwise it uses `_no_o`, including a specialized 128-byte helper.

`do_shadow_CAS`, `do_shadow_CAS_single`, and `do_shadow_CAS_double` manually shadow compare-and-swap. They compute proposed data shadows, expected-value shadows, load old shadows, bind shadows to CAS old-result temps, emit the original CAS, compute expected-equals-old using CAS comparison primops, and conditionally store data shadows if the CAS succeeded. Origin B shadows are handled when origin tracking is enabled.

`do_shadow_LLSC` treats load-linked as a load plus shadow tmp assignment and store-conditional as a normal shadow store plus a defined success result.

`do_shadow_StoreG` and `do_shadow_LoadG` handle guarded stores and loads. They check guard definedness first, then use the guarded shadow store/load machinery. `do_shadow_LoadG` maps `IRLoadGOp` conversions to equivalent V-bit widening ops.

### Origin Tracking Start

`findShadowTmpB` lazily allocates 32-bit origin shadow temps. `gen_maxU32` merges origins by unsigned max.

`gen_guarded_load_b`, `gen_load_b`, `expr2ori_Load_guarded_General`, and `gen_store_b` call the origin shadow-memory helpers (`helperc_b_load*` and `helperc_b_store*`) for sizes 1, 2, 4, 8, 16, and 32 bytes. They handle address biasing, host-word width conversion, guards, and ITE fallback origins.

`narrowTo32` and `zWidenFrom32` convert origin tags between I32 and host-sized carriers.

`schemeE` begins at the chunk end. The visible portion handles `Iex_GetI` by selecting an origin-tracking equivalent integer register-array type through `MC_(get_otrack_reg_array_equiv_int_type)`, then reading from the second shadow guest-state area at `base + 2 * total_sizeB`. The implementation is cut off mid-comment and mid-case.

## Control Flow Summary

The instrumentation flow visible in this chunk is layered:

1. Low-level constructors append new statements to `mce->sb` and classify temporaries.
2. V-bit expression translation recursively converts original IR atoms/expressions into V-bit atoms.
3. Operation-specific handlers select precise, lazy, self-shadowing, or pessimistic propagation schemes.
4. Undefinedness checks are emitted where undefined values would affect observable behavior, addresses, control, indices, or helper semantics.
5. Shadow memory and shadow guest-state reads/writes are emitted around original memory/state operations.
6. Dirty helpers are handled by summarising all annotated inputs and redistributing the summary to all annotated outputs.
7. Atomic operations are special-cased so original CAS semantics and shadow memory updates remain conditionally aligned.
8. Origin tracking begins after the V-bit path and reuses similar lazy temp and shadow-memory patterns for B/origin tags.

## State Model

V bits use zero for defined and one for undefined. Shadow value type is size-compatible with the original value but stored as integer/vector shadow types.

`tmpMap` is the authoritative mapping from original temps to current V and B shadow temps. Shadow temps are allocated lazily, and V shadows may be abandoned/reallocated after a check so the IR remains SSA-compliant.

Guest-state shadows are laid out after the guest state. V shadows use `offset + layout->total_sizeB`; origin shadows use `offset + 2 * layout->total_sizeB` in the visible origin path.

`MC_(clo_mc_level)` gates behavior:

- Level 1 suppresses undefined-value reporting and many V shadow effects.
- Level 2 performs V-bit checks without origins.
- Level 3 also computes and propagates origin tags.

`MCEnv.dlbo` and `MCEnv.tmpHowUsed` influence cheap vs expensive propagation, although the analysis that fills `tmpHowUsed` is outside this chunk.

## Dependencies

This chunk depends heavily on VEX IR APIs and types such as `IRSB`, `IRExpr`, `IRStmt`, `IRDirty`, `IRTemp`, `IRType`, `IROp`, `IRRegArray`, `IRCAS`, `IRLoadG`, `IRStoreG`, and helpers such as `newIRTemp`, `addStmtToIRSB`, `typeOfIRExpr`, `typeOfIRTemp`, `mkIRExprVec_*`, and `unsafeIRDirty_*`.

It depends on Valgrind public/tool APIs for assertions, printing, function entry conversion, xarrays, and guest layout data: `tl_assert`, `VG_(tool_panic)`, `VG_(printf)`, `VG_(fnptr_to_fnentry)`, `VG_(addToXA)`, `VG_(indexXA)`, and `VexGuestLayout`.

It depends on Memcheck globals and helpers declared elsewhere via `mc_include.h`, including `MC_(clo_mc_level)`, shadow load/store helpers (`MC_(helperc_LOADV*)`, `MC_(helperc_STOREV*)`), undefined-value failure helpers, stack uninit helpers, origin load/store helpers, and origin register-array type helper `MC_(get_otrack_reg_array_equiv_int_type)`.

It depends on host endianness macros `VG_BIGENDIAN` and `VG_LITTLEENDIAN`, host word type consistency, and constants such as `V_BITS*_DEFINED`.

## Risks And Edge Cases

Several comments explicitly identify approximate or potentially wrong behavior. Vector narrowing/widening, saturating shifts, and vector-by-vector shifts are called out near the file header as potentially pessimistic or wrong. Later comments repeat that vector shifts are not as precise as scalar shifts and may over-report undefinedness in ignored high shift-count bits.

Some unary operations return `vatom` with FIXME comments saying this is "surely not correct", including selected BCD/I128/F16/F64 conversions and bitwise Not operations. `F16toF32x4` also has a noted known-imperfect implementation chosen to avoid backend failures.

`mkLazy3` and `mkLazy4` assert on unrecognised type combinations instead of using their commented general fallback. New VEX ops or unexpected helper signatures can therefore become hard failures.

`isAlwaysDefd` panics on partial overlap with an always-defined guest-state region. This enforces layout consistency but can make layout mistakes fatal during instrumentation.

CAS shadowing is not truly atomic with the original CAS. The comments argue this is acceptable under current Valgrind scheduling assumptions, but the same logic would be risky if Valgrind became truly multi-threaded internally.

V128/V256 memory operations rely on helper decomposition and endian-specific lane offsets. Big-endian V256 store support is intentionally absent because supported big-endian targets lack 256-bit vectors.

Guarded helper calls can leave IR-mandated default values when calls do not execute. The surrounding code usually repairs these with ITEs, but the origin guarded-load path notes that the default can be a bogus high-looking origin before ITE repair.

Operation coverage is table-driven by large `switch` statements. Missing or newly introduced `IROp`s generally panic, which is appropriate for compiler IR correctness but high maintenance.

## Unresolved Cross-Chunk References

`schemeE` continues past line 7510. The origin expression semantics, statement-level origin propagation, and final interaction with V-bit instrumentation are not fully visible in this chunk.

`schemeS`, `MC_(instrument)`, `preInstrumentationAnalysis`, and final tidying are outside this line range. This chunk references their effects through `tmpHowUsed`, `HuPCa`, `HuOth`, origin tracking comments, and generated shadow statements, but the full block-level control flow is later.

The actual helper implementations for `MC_(helperc_LOADV*)`, `MC_(helperc_STOREV*)`, `MC_(helperc_value_check*)`, `MC_(helperc_b_load*)`, `MC_(helperc_b_store*)`, and stack uninit helpers are external to this file/chunk.

The VEX operation definitions and exact semantics for many `IROp`s are external. Several correctness comments depend on those semantics, especially for vector shifts, narrowing/widening, decimal/BCD, SHA, and FP conversions.

The population of `MCEnv.dlbo` and `MCEnv.tmpHowUsed` is outside this chunk. The visible operation dispatch uses them, but the policy and pre-analysis that choose cheap vs expensive propagation are later in the file.

The full original statement dispatcher that decides when to call `do_shadow_PUT`, `do_shadow_Store`, `do_shadow_Dirty`, `do_shadow_CAS`, `do_shadow_LLSC`, `do_shadow_StoreG`, and `do_shadow_LoadG` is outside this chunk.


### chunk_c65b07d3c036_0002 lines 7511-9187

# Chunk Research: chunk_c65b07d3c036_0002

Source path: `sources/valgrind/memcheck/mc_translate.c`  
Line range: 7511-9187

## Scope

This chunk begins in the middle of `schemeE()` and continues through the end of `mc_translate.c`. It covers the tail of origin-expression propagation, origin statement instrumentation, post-instrumentation tidying, startup checks for tidy helper matching, pre-instrumentation block analysis, and the public Memcheck instrumentation entry point.

## APIs and Local Entry Points

- `schemeE(MCEnv* mce, IRExpr* e)` tail, visible from line 7511 through 7622: recursively computes a 32-bit origin (`B`) atom for IR expressions when `MC_(clo_mc_level) == 3`.
- `do_origins_Dirty(MCEnv* mce, IRDirty* d)` at lines 7625-7827: propagates origin tags through dirty helper inputs and side effects.
- `do_origins_Store_guarded`, `do_origins_Store_plain`, `do_origins_StoreG`, `do_origins_LoadG` at lines 7831-7890: origin handling for stores and guarded loads/stores.
- `schemeS(MCEnv* mce, IRStmt* st)` at lines 7893-7989: statement-level origin instrumentation dispatcher.
- `sameIRValue`, `check_or_add`, and `is_helperc_value_checkN_fail` at lines 8098-8217: helpers for eliminating duplicate value-check failure calls in final tidy.
- `MC_(final_tidy)(IRSB* sb_in)` at lines 8222-8267: exported post-pass that replaces repeated guarded `MC_(helperc_value_check{0,1,4,8}_fail_{no_o,w_o})` dirty calls with `IRStmt_NoOp()`.
- `MC_(do_instrumentation_startup_checks)(void)` at lines 8277-8327: exported assertion checks for helper-name recognition.
- `isBogusAtom`, `containsBogusLiterals`, `noteTmpUsesIn`, and `preInstrumentationAnalysis` at lines 8333-8809: pre-pass for literal detection and `HowUsed` classification.
- `MC_(instrument)(...)` at lines 8812-9182: exported main VEX instrumentation callback for Memcheck.

## Control Flow

Origin expression flow:

- The visible tail of `schemeE()` handles `GetI`, `CCall`, `Load`, `ITE`, `Qop`, `Triop`, `Binop`, `Unop`, `Const`, `RdTmp`, and `Get`.
- `GetI` reads the origin-track shadow register array at `descr->base + 2 * layout->total_sizeB`, narrows it to 32 bits, merges it with the origin of the index expression, and returns the max origin.
- `CCall` folds origins from non-excluded arguments using `cee->mcx_mask`.
- Loads delegate to `gen_load_b()`, while composite expressions recursively fold child origins using `gen_maxU32()`.
- CAS comparison pseudo-ops intentionally return `mkU32(0)` as always-defined, relying on rationale elsewhere in the file.

Origin statement flow:

- `do_origins_Dirty()` first computes the origin of the dirty guard, then folds in unmasked dirty arguments, read/modify guest state ranges, memory address origins, and guarded memory read origins.
- It redistributes the resulting 32-bit origin to the dirty temp destination, written/modified guest state shadow slots, and written/modified memory bytes.
- Guest state is processed in up-to-4-byte slices and mapped through `MC_(get_otrack_shadow_offset)`. Memory effects are split into 4-, 2-, then 1-byte operations.
- Guarded guest-state writes preserve the old origin slot when the guard is false via an `IRExpr_ITE`.
- `schemeS()` dispatches statement kinds to origin-specific helpers before the original statement is copied by `MC_(instrument)`. It skips `AbiHint`, no-ops, exits, marks, and memory bus events. CAS origin work is not handled here; the later main loop delegates CAS entirely to `do_shadow_CAS()`.

Final tidy flow:

- `MC_(final_tidy)()` scans statements forward.
- For dirty statements whose callee name matches one of the value-check fail helpers, it checks whether the same callee address and an equivalent guard expression have already appeared.
- If so, the dirty call is replaced with `IRStmt_NoOp()`. Otherwise, the pair is recorded in a bounded 16-entry sliding window.
- `sameIRValue()` only proves equality for constants, tmp reads, unary/binary expressions, and ITEs. It deliberately returns false for `Get`, `GetI`, and `Load` because those are not SSA-stable.

Pre-instrumentation analysis flow:

- `preInstrumentationAnalysis()` allocates one `HowUsed` slot per original temp and performs one reverse pass over the input IRSB.
- It also checks for "bogus" magic literals via `containsBogusLiterals()` and `isBogusAtom()`.
- Jump targets, load/store addresses, exits, `PutI` indices, `GetI` indices, and LLSC addresses are marked `HuPCa` where the value is only PCast/address-tested.
- General data uses are marked `HuOth`.
- Add32/Add64 operands inherit the demand on the result, allowing address-only add trees to use cheaper definedness propagation in auto mode.

Main instrumentation flow:

- `MC_(instrument)()` rejects host/guest word-size mismatches, copies the input IRSB without statements, initializes `MCEnv`, and selects cheap/expensive/auto detail levels from `MC_(clo_expensive_definedness_checks)`.
- In `EdcAUTO`, target-specific defaults are set with `VGA_*` conditionals, then `preInstrumentationAnalysis()` is used. If bogus literals are present, all operations are forced expensive and the temporary-use analysis is discarded.
- A `tmpMap` extended array is initialized with one original-temp entry per input temp.
- Preamble statements before the first `Ist_IMark` are copied without normal instrumentation, then any preamble temps are given defined V shadows and, at memcheck level 3, zero origin B shadows.
- The main loop optionally runs `schemeS()` for origin tracking, then emits V-bit/value instrumentation per statement kind and finally copies the original statement, except CAS, which is copied internally by `do_shadow_CAS()`.
- After all statements, the block `next` expression is checked with `complainIfUndefined()`. Temporary maps and analysis memory are freed before returning the output IRSB.

## State and Data Dependencies

- `MCEnv` is the central mutable instrumentation state. This chunk uses `mce->sb`, `mce->layout`, `mce->hWordTy`, `mce->tmpMap`, `mce->tmpHowUsed`, `mce->dlbo`, and `mce->trace`.
- Origin state is encoded as 32-bit B shadow values. Guest register origins live in a second shadow area at offsets based on `2 * layout->total_sizeB`.
- V-bit shadow state is produced in the main `MC_(instrument)()` switch through helpers such as `expr2vbits()`, `do_shadow_PUT()`, `do_shadow_Store()`, `do_shadow_Dirty()`, and related routines defined earlier.
- `tmpMap` must stay aligned with `sb_out->tyenv->types_used`; the final assertion at line 9173 checks that no temp-management drift occurred.
- `tmpHowUsed` is optional. When present, it drives auto detail selection for expression instrumentation; when absent, statement `WrTmp` uses default-safe `HuOth`.
- `Pairs` in final tidy is a bounded local cache for `(callee address, guard expression)` pairs, with an extra sentinel entry used for bounds checking.

## External and Cross-File Dependencies

- VEX IR APIs and types: `IRSB`, `IRStmt`, `IRExpr`, `IRDirty`, `IRStoreG`, `IRLoadG`, `IRRegArray`, `IRCAS`, `IRTemp`, `IRType`, `Iex_*`, `Ist_*`, `Iop_*`, `ILGop_*`, `Ifx_*`, `IRStmt_*`, `IRExpr_*`, `mkIRPutI`, `mkIRRegArray`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, `isFlatIRStmt`, and pretty-printers.
- Valgrind core utilities: `VG_(calloc)`, `VG_(free)`, `VG_(newXA)`, `VG_(addToXA)`, `VG_(sizeXA)`, `VG_(deleteXA)`, `VG_(hintSizeXA)`, `VG_(memset)`, `VG_(strcmp)`, `VG_(printf)`, and `VG_(tool_panic)`.
- Memcheck globals/options: `MC_(clo_mc_level)`, `MC_(clo_expensive_definedness_checks)`, `MC_(get_otrack_shadow_offset)`, and `MC_(get_otrack_reg_array_equiv_int_type)`.
- Architecture conditionals `VGA_x86`, `VGA_amd64`, `VGA_ppc64le`, `VGA_arm64`, and `VGA_arm` tune auto instrumentation detail.

## Risks and Edge Cases

- The chunk starts mid-`schemeE()`; the behavior for earlier expression tags and the setup contract for this function are outside this report's line range.
- `schemeE()` contains FIXME comments for `Iex_Get` and `schemeS()` contains one for `Ist_Put`: both return or insert `IRExpr_Get(...)` directly even though the surrounding convention expects atoms.
- `do_origins_Dirty()` assumes dirty metadata accurately describes all guest state and memory effects. Missing `fxState`, `mFx`, or `mcx_mask` metadata can cause under-propagated origins.
- Dirty memory and guest-state origin propagation is chunked into 4/2/1-byte pieces; incorrect offset/size handling would smear origins or miss trailing bytes.
- Guarded origin writes rely on repeated evaluation or assignment of guards; correctness depends on guard expressions being safe in this IR context and optimization removing redundant computations.
- `sameIRValue()` is intentionally conservative. That avoids unsafe deletion but may leave redundant checks when guards are semantically equivalent but not syntactically handled.
- `is_helperc_value_checkN_fail()` depends on exact helper symbol names. `MC_(do_instrumentation_startup_checks)()` covers current expected names, but new helper variants must update both the matcher and startup checks.
- `containsBogusLiterals()` assumes flat IR and panics on unexpected expression shapes. It is safe only after upstream VEX flattening invariants hold.
- `preInstrumentationAnalysis()` comments acknowledge possible imprecision for `StoreG` and `LoadG`, currently marking address, data/alt, and guard as `HuOth` rather than potentially cheaper address-only use.
- `MC_(instrument)()` assumes every block has at least one `Ist_IMark`; it asserts after copying the preamble.
- CAS is a special path: origin handling is skipped in `schemeS()` and must be done by `do_shadow_CAS()` earlier in the file. Bugs there would bypass this chunk's normal origin pipeline.

## Unresolved Cross-Chunk References

- The definition start of `schemeE()` is before line 7511, including earlier expression cases and its full preconditions.
- `zWidenFrom32()`, `narrowTo32()`, `gen_maxU32()`, `gen_load_b()`, `gen_guarded_load_b()`, `gen_store_b()`, `expr2ori_Load_guarded_General()`, `findShadowTmpB()`, `findShadowTmpV()`, `assign()`, `assignNew()`, `stmt()`, `mkU32()`, `mkexpr()`, and `definedOfType()` are defined before this chunk.
- Value-shadow helpers called by `MC_(instrument)()` are outside this range: `expr2vbits()`, `do_shadow_PUT()`, `do_shadow_PUTI()`, `do_shadow_Store()`, `do_shadow_StoreG()`, `do_shadow_LoadG()`, `do_shadow_Dirty()`, `do_AbiHint()`, `do_shadow_CAS()`, `do_shadow_LLSC()`, and `complainIfUndefined()`.
- Data structures and enums such as `MCEnv`, `TempMapEnt`, `HowUsed`, `HuUnU`, `HuPCa`, `HuOth`, `DetailLevelByOp`, `DLcheap`, `DLauto`, `DLexpensive`, and `Edc*` are declared earlier.
- Comments referenced by this chunk, including `COMMENT_ON_CasCmpEQ` and CAS-origin rationale in `do_shadow_CAS()`/`do_shadow_LLSC()`, are outside the visible line range.

