# Research: sources/valgrind/VEX/priv/host_riscv64_isel.c

## Purpose

`host_riscv64_isel.c` lowers VEX IR superblocks (`IRSB`) into RISC-V64 host instructions represented by `RISCV64Instr`. It maps IR temporaries to virtual host registers, selects integer and floating-point expressions, lowers statements and exits, marshals helper calls according to the RISC-V64 calling convention, emits event-check/profiling pseudo-instructions, and returns an `HInstrArray` for later register allocation and emission.

This file is the RISC-V64 instruction selector. It does not emit bytes directly; it builds the abstract host instruction stream consumed by `host_riscv64_defs.c`.

## Important APIs/data structures

- `ISelEnv` carries immutable selection context (`IRTypeEnv`, IRTemp-to-HReg maps, host capabilities, chaining mode, maximum guest address) and mutable output state (`HInstrArray`, virtual-register counter, previous FP rounding-mode expression).
- `lookupIRTemp()` maps an `IRTemp` to its assigned virtual `HReg`.
- `addInstr()` appends a `RISCV64Instr` to the output array and optionally traces selected virtual code.
- `newVRegI()` and `newVRegF()` allocate new integer and FP virtual registers.
- `set_fcsr_rounding_mode()` converts a VEX `IRRoundingMode` expression into a RISC-V `frm` value and writes CSR `frm` through `RISCV64Instr_CSRRW`.
- `mightRequireFixedRegs()` and `doHelperCall()` implement helper-call argument marshalling, fixed-register avoidance, return-location handling, and conditional calls.
- `iselIntExpr_R()` lowers 1/8/16/32/64-bit integer expressions into integer virtual registers.
- `iselInt128Expr()` lowers selected 128-bit integer expressions into high/low integer register pairs.
- `iselFltExpr()` lowers 32-bit and 64-bit floating-point expressions into FP virtual registers.
- `iselStmt()` lowers IR statements such as stores, puts, temporary writes, dirty calls, LLSC, CAS, fences, and exits.
- `iselNext()` lowers the block terminator.
- `iselSB_RISCV64()` is the top-level selector entry point declared in the header.

## Control Flow

Selection starts in `iselSB_RISCV64()`. It asserts the host architecture is RISC-V64 and little-endian, checks `RISCV64Instr` size, initializes an `ISelEnv`, allocates virtual registers for every IR temporary based on its IR type, and sets the chaining, profiling, and max-guest-address context. The first emitted instruction is always `RISCV64Instr_EvCheck`; if profiling is requested, `RISCV64Instr_ProfInc` follows. The selector then visits each IR statement with `iselStmt()` and emits the final control transfer with `iselNext()`.

Integer expression selection is handled by `iselIntExpr_R_wrk()`. It supports temp reads, little-endian integer loads, arithmetic and logical binops, shifts, multiplication/division, comparisons, max unsigned 32-bit, 32/64 packing and extraction patterns, integer/FP conversions, FP comparisons, unary not/extension/truncation/reinterpretation operations, guest-state gets, integer helper calls, constants, and integer ITE. The backend intentionally represents 8/16/32-bit integer results as sign-extended 64-bit values and 1-bit results as zero-extended values, so signed extensions to 64 can be no-ops while truncations need explicit sign-extension.

The 128-bit selector handles selected pairs: signed/unsigned 64x64 multiply into high/low halves, signed/unsigned divmod into remainder/quotient halves, and `64HLto128`.

Floating-point selection is handled by `iselFltExpr_wrk()`. It supports temp reads, little-endian FP loads, fused multiply-add for F32/F64, rounded add/multiply/divide/subtract forms, square root, integer-to-FP and FP-to-FP conversions, min/max number operations, negation/absolute value via sign-injection operations, reinterpretation between integer and FP values, guest-state gets, and FP ITE through `RISCV64Instr_FpCSEL`.

Helper calls flow through `doHelperCall()`. It counts arguments, validates `GSPTR` and `VECRET` usage, optionally allocates stack space for vector returns, chooses a fast scheme when arguments are simple and unconditional, otherwise computes arguments into temporaries before moving them into ABI registers. Integer args use `x10` through `x17`; FP args use `f10` through `f17`. Return locations support no return, integer returns, and stack-relative vector returns.

Statement selection handles memory stores, guest-state puts, temporary assignments, dirty helper calls, 32-bit load-linked/store-conditional, singleton 32/64-bit CAS, fences, no-op markers, and exits. Exits to known boring destinations become `XDirect` when chaining is allowed, with forward edges targeting the fast entry point. Indirect boring/call/return transfers become `XIndir` when chaining is allowed. Unsupported or special jump kinds become `XAssisted` when they match the accepted jump-kind list.

## Dependencies

This file includes `host_riscv64_defs.h`, `main_globals.h`, and `main_util.h`. It depends on the instruction constructors and constants declared in the RISC-V64 backend header, including `get_baseblock_register()`, `BASEBLOCK_OFFSET_ADJUSTMENT`, register helpers, and all `RISCV64Instr_*` constructors.

It uses VEX IR types and helpers such as `IRSB`, `IRStmt`, `IRExpr`, `IRTypeEnv`, `IRDirty`, `IRCAS`, `IRCallee`, `IRJumpKind`, `typeOfIRExpr()`, `typeOfIRTemp()`, `sizeofIRType()`, `IRExpr_Const()`, and IR constants/ops. It also uses generic host-instruction infrastructure (`HInstrArray`, `addHInstr`, `mkHReg`, `HReg`, `RetLoc`) and VEX diagnostics/assertions (`vassert`, `vpanic`, `ppIRExpr`, `ppIRStmt`, `ppIRJumpKind`, `vex_traceflags`).

## Integration Points

`iselSB_RISCV64()` is called by the VEX translation pipeline to convert an optimized IR superblock into a host instruction array. Its output is consumed by the generic register allocator and then by the RISC-V64 emitter.

The file integrates tightly with `host_riscv64_defs.h` and `host_riscv64_defs.c`: every selected operation is expressed through `RISCV64Instr_*` constructors, and all later allocator/emitter behavior depends on the instruction tags and operands chosen here.

Guest-state access integrates through `x8/s0` from `get_baseblock_register()` and the 2048-byte baseblock offset adjustment. IR `Get`, `Put`, event-counter, fail-address, and instruction-pointer updates all rely on this addressing convention.

Helper-call integration follows the RISC-V64 ABI by moving integer arguments into `x10`-`x17`, floating-point arguments into `f10`-`f17`, and reading integer returns from `x10`.

Control-flow integration uses `XDirect`, `XIndir`, and `XAssisted` pseudo-instructions so the runtime can chain, dispatch indirect exits, or report assisted jump reasons.

FP integration uses CSR `frm` updates for rounded operations and caches the last rounding-mode expression to avoid redundant CSR writes.

## Risks

Unsupported IR shapes call `vpanic()`. This is intentional for a backend selector, but adding new IR-producing optimizations can expose missing patterns quickly.

The sign-extension convention for narrow integer values is unusual relative to many backends. New integer patterns must preserve the invariant that 8/16/32-bit results are sign-extended to 64 bits and 1-bit results are zero-extended.

Most memory loads/stores compute the address into a register and use offset zero. TODO comments note missed optimizations for small immediate address offsets; implementing those requires careful offset-range and sign-extension handling.

Helper-call marshalling is correctness-sensitive. The fast scheme assumes simple argument expressions will not use fixed registers; if `mightRequireFixedRegs()` becomes too permissive, argument registers could be clobbered before the call.

Rounding-mode management relies on SSA-like identity of `RdTmp` expressions for redundancy elimination. Any new FP selection path that performs rounded operations must route through `set_fcsr_rounding_mode()`.

Only selected LLSC and CAS forms are implemented. LLSC supports 32-bit operations; singleton CAS supports 32-bit and 64-bit operations; doubleword CAS and other widths are not selected here.

Control-flow lowering has a bounded accepted jump-kind list. New or unusual `IRJumpKind` values must be added deliberately in both `iselStmt()` exits and `iselNext()`.

All baseblock-relative offsets must fit signed 12-bit RISC-V addressing after subtracting `BASEBLOCK_OFFSET_ADJUSTMENT`; larger layouts will assert.

## Test/Build Signals

No build or test command was run for this research item. Source-level signals include architecture and endianness assertions in `iselSB_RISCV64()`, `RISCV64Instr` size assertion, type assertions around expression selectors, guest-state offset range checks, argument-count checks, vector-return consistency checks, and panics that print the unsupported IR expression or statement before aborting.

Useful verification after changing this file would include VEX IR-to-host selection tests for integer arithmetic, comparisons, truncation/extension, 128-bit multiply/divmod, FP arithmetic and conversions with rounding modes, helper calls with integer and FP arguments, dirty calls with guards, LLSC, CAS, memory fences, guest-state `Get`/`Put`, direct and indirect exits, no-chaining assisted exits, event checks, and profiler insertion.
