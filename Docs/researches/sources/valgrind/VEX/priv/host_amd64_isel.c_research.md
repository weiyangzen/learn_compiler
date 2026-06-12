# Research: sources/valgrind/VEX/priv/host_amd64_isel.c

## Purpose

`host_amd64_isel.c` is the AMD64 host instruction selector for VEX. It lowers a VEX `IRSB` into an `HInstrArray` of `AMD64Instr` objects, choosing integer, floating-point, SIMD, helper-call, memory, and control-flow instruction forms for an AMD64 host.

The file owns the AMD64-specific selection environment, virtual-register assignment for IR temporaries, expression selection for scalar and vector IR types, statement lowering, dirty-helper call marshalling, event-check/profiling prologue emission, and final block-exit selection.

## Important APIs and Data Structures

The exported entry point is `iselSB_AMD64(...)`. It accepts an `IRSB`, AMD64 host architecture metadata, event-check offsets, chaining policy, profiling flag, and maximum guest address, then returns a populated `HInstrArray`.

The central local structure is `ISelEnv`. It carries the immutable `IRTypeEnv`, maps `IRTemp` values to virtual `HReg`s, maps 128-bit integer and 256-bit vector temporaries to high/low register pairs, records host hardware capabilities, stores chaining and maximum-address policy, and accumulates selected instructions.

Important selector families include:

- `iselIntExpr_R`, `iselIntExpr_RMI`, `iselIntExpr_RI`, `iselIntExpr_RM`, and `iselIntExpr_AMode` for integer expressions and AMD64 addressing/immediate forms.
- `iselCondCode_C` and `iselCondCode_R` for condition-code expressions either as host flags or materialized integer booleans.
- `iselInt128Expr` for 128-bit integer register pairs.
- `iselFltExpr` and `iselDblExpr` for scalar `F32`/`F64` values in XMM registers.
- `iselVecExpr` for `V128` values and `iselDVecExpr` for `V256` values represented as two `V128` registers.
- `iselStmt` for IR statements and `iselNext` for block terminators.

Local helper APIs include `addInstr`, `newVRegI`, `newVRegV`, `lookupIRTemp`, `lookupIRTempPair`, `doHelperCall`, `genGuestArrayOffset`, SSE/x87 rounding-mode setters, and vector constant helpers.

## Control Flow

`iselSB_AMD64` validates the host as AMD64 little-endian, checks that only known AMD64 hardware-capability bits are present, allocates one or two virtual registers per IR temporary based on type, emits the mandatory event check, optionally emits a profiling increment, then iterates through every IR statement with `iselStmt`. It finishes by lowering `bb->next` through `iselNext` and records the final virtual-register count.

Expression selection is split by value kind. Integer expressions are reduced into registers, immediates, memory operands, or address modes depending on the consumer. The selector recognizes common arithmetic, logical, shift, extension, compare, load, guest-state access, conditional, helper-call, and 128-bit multiply/divide patterns. Address-mode selection tries to preserve IR `Add64` expressions as AMD64 effective addresses so later stores, loads, and `WrTmp` operations can use `LEA` or memory forms.

Floating-point and SIMD selection is mostly direct SSE lowering with targeted fallbacks. Scalar `F32` and `F64` values use XMM registers, SSE loads/stores, conversions, comparisons, and arithmetic. Some x87 operations, such as transcendental and rounding-to-integer operations, spill through stack memory and use x87 instructions. `Iop_MAddF32` and `Iop_MAddF64` use FMA3 instructions when available; otherwise they call either AMD64 FMA4 helpers from `host_amd64_maddf.*` or generic multiply-add helpers. `V128` and `V256` operations are selected as SSE operations over one or two XMM registers, with helper calls for operations that have no convenient native instruction in this selector.

`doHelperCall` handles helper-call argument marshalling. It supports up to six 64-bit arguments in the AMD64 integer argument registers, with special handling for `IRExpr_GSPTR` and stack-allocated vector return slots represented by `IRExpr_VECRET`. It chooses a fast direct-to-argument-register scheme for simple unconditional calls and a conservative temporary-register scheme when guarded calls, vector returns, or complex argument expressions are involved.

`iselStmt` lowers guarded loads/stores, normal stores, guest-state puts, indexed guest-state puts, temporary writes, dirty-helper calls, memory fences, compare-and-swap operations, instruction marks, ABI hints, no-ops, and conditional exits. `iselNext` lowers final exits into direct, indirect, or assisted transfer instructions depending on jump kind, constant target availability, and chaining policy.

## Dependencies

The file includes VEX IR and utility headers: `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `ir_match.h`, `main_util.h`, and `main_globals.h`.

Host-side dependencies are `host_generic_regs.h`, `host_generic_simd64.h`, `host_generic_simd128.h`, `host_generic_simd256.h`, `host_generic_maddf.h`, `host_amd64_maddf.h`, and `host_amd64_defs.h`. These provide register classes, AMD64 instruction constructors, condition-code and SSE operation enums, generic SIMD helper functions, and AMD64-specific FMA4 helper declarations.

The selector assumes AMD64 System V style integer argument registers in its helper-call path: `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, and `%r9`. It also assumes `%rbp` addresses the guest state/base block and `%rsp` is available for temporary spill slots and vector return areas.

## Integration Points

`iselSB_AMD64` is the integration point between VEX IR blocks and the AMD64 host backend. Its output `HInstrArray` is consumed by later host-instruction processing, including register allocation and final emission.

The file integrates directly with `host_amd64_defs.h` through constructors such as `AMD64Instr_Alu64R`, `AMD64Instr_SseLdSt`, `AMD64Instr_Call`, `AMD64Instr_XDirect`, `AMD64Instr_XIndir`, and `AMD64Instr_XAssisted`.

It integrates with generic SIMD helpers by emitting helper calls for selected vector operations such as wide multiply, min/max, compare, permutation, narrowing, and shifts. It integrates with `host_amd64_maddf.c` by selecting `h_amd64_calc_MAddF32_fma4` and `h_amd64_calc_MAddF64_fma4` when FMA4 is available and FMA3 is not used inline.

Guest-state integration happens through `%rbp`-relative addressing for `Get`, `Put`, `GetI`, and `PutI`, and through block exit instructions that update the guest instruction-pointer slot before leaving generated code.

## Risks

Correctness risks are high because this file encodes instruction semantics, register constraints, stack discipline, condition-code use, and hardware-feature gating. A wrong selector case can silently miscompile guest code.

Helper calls are ABI-sensitive. `doHelperCall` only supports a constrained argument/return subset; helper signatures, vector-return conventions, and `IRExpr_GSPTR`/`IRExpr_VECRET` placement must match the IR that reaches this backend.

Floating-point rounding is delicate. The file contains multiple `XXXROUNDINGFIXME` comments around scalar, vector, and multiply-add lowering paths, and manually changes/restores SSE or x87 rounding state in selected conversion and rounding cases.

Vector and 256-bit behavior is represented with 128-bit host vector registers. Lane ordering, high/low register pairing, stack spill layout, and helper-memory layout must stay consistent across `iselVecExpr`, `iselDVecExpr`, statements, and dirty-helper returns.

Hardware-capability checks affect behavior. FMA3, FMA4, SSSE3, F16C, CX16, AVX, AVX2, BMI, LZCNT, RDRAND, and RDSEED gates must match both the host instruction constructors and the frontend IR patterns that can arrive here.

## Test and Build Signals

No build or test suite was run for this report. The source has built-in diagnostic signals: pervasive `vassert` checks for host architecture, endianness, register classes, supported temporary types, helper-call shape, return locations, CAS width support, and condition/vector reduction invariants; unsupported IR paths print the offending IR and call `vpanic`.

Focused verification after changes should include AMD64-host VEX builds, IR-to-host-code tests covering integer operations, condition codes, helper calls, dirty calls, CAS, guarded memory operations, direct/indirect exits, scalar floating-point conversions, FMA3/FMA4/generic multiply-add paths, `V128` and `V256` SIMD operations, and hardware-capability combinations.
