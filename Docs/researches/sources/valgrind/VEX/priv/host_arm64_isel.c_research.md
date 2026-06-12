# Research: sources/valgrind/VEX/priv/host_arm64_isel.c

## Purpose

`host_arm64_isel.c` lowers VEX IR superblocks to the ARM64 host backend instruction representation declared in `host_arm64_defs.h`. It selects integer, condition-code, scalar FP, vector, 128-bit integer, 256-bit vector, memory, helper-call, atomic, and exit instructions into an `HInstrArray`.

The file is the ARM64 host instruction selector: it bridges architecture-neutral VEX IR and the ARM64-specific instruction abstraction that later register allocation and emission consume.

## Important APIs and Data Structures

- `ISelEnv`: carries the IR type environment, IRTemp-to-virtual-register maps, high-half maps for `I128`/`V256`, output instruction array, virtual-register counter, host capabilities, chaining policy, maximum guest address, and cached FP rounding-mode expression.
- Top-level entry point: `iselSB_ARM64(...)`.
- Register allocation helpers: `lookupIRTemp`, `lookupIRTempPair`, `newVRegI`, `newVRegD`, `newVRegV`, and `addInstr`.
- Address and operand selectors: `iselIntExpr_AMode`, `iselIntExpr_RIA`, `iselIntExpr_RIL`, `iselIntExpr_RI6`, plus logical-immediate helper `mb_mkARM64RIL_I`.
- Expression selectors: `iselCondCode_C`, `iselCondCode_R`, `iselIntExpr_R`, `iselInt128Expr`, `iselV128Expr`, `iselDblExpr`, `iselFltExpr`, `iselF16Expr`, and `iselV256Expr`.
- Statement and terminator selectors: `iselStmt` and `iselNext`.
- Helper-call machinery: `mightRequireFixedRegs` and `doHelperCall`.
- Rounding and status helpers: `set_FPCR_rounding_mode`, FPSR/Q-bit handling around saturating vector operations.
- Utility lowering helpers: baseblock address builders, zero/sign extension helpers, shifted-register pattern matching, and ARM64 logical-immediate recognition.

## Control Flow

`iselSB_ARM64` validates the host architecture and little-endian host state, creates the selector environment, allocates one or two virtual registers for each IR temporary based on type, emits the mandatory event check, optionally emits a profiling increment, selects each IR statement with `iselStmt`, selects the block terminator with `iselNext`, records the final virtual-register count, and returns the completed `HInstrArray`.

`iselStmt` handles memory stores, guest-state `PUT`, temporary writes, dirty helper calls, load-linked/store-conditional, compare-and-swap, memory fences, instruction marks, ABI hints, no-ops, and conditional exits. Supported memory operations are little-endian. Guest-state accesses use `X21` as the baseblock pointer. Exits become direct, indirect, or assisted transfer instructions depending on jump kind, known target, and chaining policy.

Expression selection is recursive. Integer expressions try addressing and immediate forms first where useful, then emit ARM64 arithmetic, logic, shift, multiply, compare, conversion, helper-call, and conditional-select instructions. Condition expressions either return an ARM64 condition code after setting flags or materialise a 0/1 value in a register. FP and vector selectors emit scalar/vector loads, moves, conversions, arithmetic, comparisons, narrowing, widening, lane movement, rounding-mode setup, and saturation-status collection.

`doHelperCall` marshals helper arguments into `x0` through `x7`. It uses a fast path when arguments are simple and unconditional, and a slow path that evaluates arguments into temporaries before moving them to fixed argument registers. `V128` returns are passed through caller-allocated stack space using `IRExpr_VECRET`.

## Dependencies

- Includes VEX core IR and utility headers: `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `ir_match.h`, `main_util.h`, and `main_globals.h`.
- Depends on generic host abstractions: `host_generic_regs.h` and `host_generic_simd64.h`.
- Depends on `host_arm64_defs.h` for all ARM64 register, operand, instruction, and backend constructor declarations.
- Uses helper functions such as `h_calc_udiv32_w_arm_semantics`, signed/unsigned division helpers, `typeOfIRExpr`, `typeOfIRTemp`, `addHInstr`, `LibVEX_Alloc_inline`, `newHInstrArray`, `vassert`, `vpanic`, and VEX tracing flags.

## Integration Points

- Called by the VEX host backend through `iselSB_ARM64`, producing instruction arrays for the ARM64 register allocator and emitter.
- Consumes the guest-state layout convention that `X21` points at the baseblock/guest-state area.
- Produces `EvCheck`, `ProfInc`, `XDirect`, `XIndir`, and `XAssisted` pseudo-instructions that later dispatcher, chaining, and profiling machinery understand.
- Relies on `host_arm64_defs.h` constructors and on later register-use/mapping logic knowing fixed-register conventions for calls, atomics, CAS/CASP, and helper returns.
- Integrates with VEX IR helper calls through `IRExpr_CCall`, `IRDirty`, `IRExpr_VECRET`, and `IRExpr_GSPTR`.
- Uses ARM64 FPCR/FPSR instructions to implement IR rounding modes and vector saturation Q-flag reporting.

## Risks

- Addressing modes are access-size-sensitive. Passing the wrong IR type to `iselIntExpr_AMode` can select a scaled offset that addresses the wrong byte.
- The selector deliberately leaves upper bits arbitrary for some narrower integer results. Callers must mask or extend when semantics require it.
- `iselCondCode_C` and `iselCondCode_R` are mutually recursive; new condition patterns must avoid cycles that never bottom out.
- Rounding-mode caching in `set_FPCR_rounding_mode` is correct only if every FP operation that needs rounding goes through this helper.
- Helper-call fast-path safety depends on `mightRequireFixedRegs` conservatively identifying expressions that could clobber fixed argument registers.
- Several unsupported IR shapes call `vpanic`; widening supported IR requires careful addition across integer, FP, vector, helper-call, and statement selectors.
- Atomic and CAS paths use hard-coded fixed registers documented in the instruction definitions. Any mismatch with emission or register-use descriptions can corrupt values around atomics.
- `V256` support is partial and mainly covers pair construction/extraction and saturating shift forms that return a Q flag.

## Test and Build Signals

- A successful ARM64 host VEX build checks that selected instruction constructors and helper declarations are consistent.
- IR-to-code tests should cover integer loads/stores, guest-state `GET`/`PUT`, arithmetic immediates, shifted-register patterns, logical immediates, sign/zero extension, condition materialisation, and direct/indirect/assisted exits.
- FP tests should cover F16/F32/F64 arithmetic, conversions, comparisons, fused multiply-add/subtract, square root, rounding modes, FPCR updates, and ITE selects.
- Vector tests should cover common NEON operations, lane extraction/insertion, immediate shifts, narrowing/widening, saturation with FPSR.Q reporting, and `V256` pair cases.
- Helper-call tests should exercise unconditional and guarded dirty calls, integer returns, `V128` stack returns, and argument counts up to `ARM64_N_ARGREGS`.
- Atomic tests should cover LL/SC, paired LL/SC, CAS, CASP, memory fences, and reservation clearing across 1, 2, 4, 8, and where supported 16-byte operations.
- Runtime dispatcher tests should verify event checks, profiling increments, forward-edge fast chaining, disabled chaining assisted exits, and special jump kinds such as syscall, cache flush, trap, bus, and yield.
