# Research: sources/valgrind/VEX/priv/guest_riscv64_toIR.c

## Purpose

This file is the RISC-V 64-bit VEX front end. It decodes guest RISC-V instructions from the input byte stream and emits VEX IR statements into an `IRSB`. It supports 16-bit compressed instructions, 32-bit standard instructions, Valgrind special instruction sequences, integer control flow, loads/stores, arithmetic, atomics, single-precision and double-precision floating point, and floating-point CSRs.

The translator is intentionally self-contained: it defines local IR construction helpers, guest-state offsets, register accessors, instruction-name helpers, extension-specific decoders, a dispatcher over compressed versus standard encodings, and the public `disInstr_RISCV64` entry point.

## Important APIs/Data Structures

- `disInstr_RISCV64`: top-level decoder entry point matching the generic VEX disassembler contract. It validates `VexArchRISCV64`, requires a little-endian host, invokes `disInstr_RISCV64_WRK`, updates PC for continuing instructions, and returns `Ijk_NoDecode` on failures.
- `disInstr_RISCV64_WRK`: per-instruction worker that initializes `DisResult`, fetches the instruction, handles Valgrind special preamble sequences, dispatches compressed or standard instructions, and preserves failure defaults.
- `dis_RV64C`: decodes compressed RV64C instruction quadrants, including compressed loads/stores, integer operations, jumps, branches, stack-pointer forms, and traps.
- `dis_RISCV64_standard`: dispatches 32-bit instructions through `dis_RV64I`, `dis_RV64M`, `dis_RV64A`, `dis_RV64F`, `dis_RV64D`, and `dis_RV64Zicsr`.
- `dis_RV64I`: decodes the base integer ISA, including branches, jumps, loads/stores, arithmetic/logical operations, fences, `ecall`, `ebreak`, and 32-bit word operations.
- `dis_RV64M`: decodes multiply, divide, and remainder operations, including word forms.
- `dis_RV64A`: decodes load-reserved/store-conditional and AMO operations. It emits `IRStmt_LLSC` when available, or fallback state/CAS logic when `abiinfo->guest__use_fallback_LLSC` is set.
- `dis_RV64F` and `dis_RV64D`: decode single and double floating-point loads/stores, arithmetic, fused multiply-add variants, sign injection, min/max, conversions, comparisons, class, and bit moves.
- `dis_RV64Zicsr`: decodes CSR read/write/set/clear for `fflags`, `frm`, and `fcsr`.
- Register helpers: `getIReg64`, `putIReg64`, `getIReg32`, `putIReg32`, `getFReg64`, `putFReg64`, `getFReg32`, `putFReg32`, `getFCSR`, `putFCSR`, and `putPC`.
- IR helpers: `mkU64`, `mkU32`, `mkU8`, `mkexpr`, `unop`, `binop`, `triop`, `qop`, `loadLE`, `storeLE`, `stmt`, `assign`, `newTemp`, `widenSto64`, and `narrowFrom64`.
- Floating-point support helpers: `mk_get_rounding_mode` maps RISC-V rounding modes to IR rounding constants; `accumulateFFLAGS` ORs helper-produced flags into guest `fcsr`.

Important state offsets are defined with `offsetof(VexGuestRISCV64State, ...)` for all integer registers, floating registers, PC, `fcsr`, client-request fields, no-redirection address, and fallback LLSC fields.

## Control Flow

The top-level control flow is:

1. `disInstr_RISCV64` verifies the architecture and little-endian host assumption, then calls `disInstr_RISCV64_WRK` with `guest_code + delta`.
2. `disInstr_RISCV64_WRK` initializes `DisResult`, reads either a 16-bit or 32-bit instruction with `getInsn`, emits trace output when enabled, and checks for the 16-byte Valgrind special preamble.
3. Special instruction handling recognizes four 20-byte forms: client request, read `guest_NRADDR` into `a3`, branch-and-link to no-redirection target in `t0`, and IR injection with instruction-cache invalidation.
4. Normal instruction handling uses bits `[1:0]` to choose `dis_RV64C` for compressed instructions or `dis_RISCV64_standard` for 32-bit instructions.
5. Extension decoders use sequential `if` patterns over opcode/funct fields, emit IR for the first matching form, set `DisResult` for control-flow stops, and return `True`.
6. If decoding succeeds and `whatNext` remains `Dis_Continue`, `disInstr_RISCV64` writes `guest_IP + len` to PC. If the decoder stopped explicitly, the decoder-specific PC and jump kind are preserved.
7. If decoding fails, optional diagnostics print the raw instruction bits, PC is reset to the current guest IP, length is set to zero, and jump kind becomes `Ijk_NoDecode`.

Within instruction families, control-flow instructions emit `IRStmt_Exit` for conditional branches and set `Ijk_Call`, `Ijk_Ret`, `Ijk_Boring`, `Ijk_Sys_syscall`, `Ijk_SigTRAP`, `Ijk_ClientReq`, `Ijk_NoRedir`, or `Ijk_InvalICache` as appropriate. Memory instructions always use little-endian loads/stores. Atomic instructions add memory fences for acquire/release bits and use CAS retry exits for AMOs.

Floating-point arithmetic generally emits the VEX IR operation for the result and a clean helper CCall for architectural flags. The helper return is accumulated into guest `fcsr`; `fclass` instructions are implemented directly as helper CCalls returning the class mask.

## Dependencies

- `libvex_guest_riscv64.h` provides `VexGuestRISCV64State` and guest-state layout fields.
- `guest_riscv64_defs.h` provides helper declarations and the public translator declaration.
- `main_globals.h` supplies tracing globals such as `vex_traceflags`.
- `main_util.h` supplies utilities such as `vex_printf`, `vex_sprintf`, `vex_bzero`, `vex_sx_to_64`, `vassert`, `vpanic`, and `vex_inject_ir`.
- VEX IR types and constructors are used throughout: `IRSB`, `IRStmt`, `IRExpr`, `IRTemp`, `IRConst`, `IROp`, `IRType`, `IRJumpKind`, `IRStmt_Exit`, `IRStmt_LLSC`, `IRStmt_CAS`, `IRStmt_MBE`, `mkIRCAS`, and `mkIRExprCCall`.
- The floating-point decoders depend on helper implementations in `guest_riscv64_helpers.c` for accurate RISC-V `fflags` and `fclass` behavior.
- The atomic decoder depends on `VexAbiInfo`, especially `guest__use_fallback_LLSC`, to choose LLSC IR versus fallback CAS state.

## Integration Points

- The file is the architecture-specific `DisOneInstrFn` target for RISC-V 64-bit basic-block translation.
- Helper names and signatures in `mkIRExprCCall` must match `guest_riscv64_defs.h` and `guest_riscv64_helpers.c`.
- Guest-state offsets must match `VexGuestRISCV64State`; every `Put` and `Get` depends on that layout.
- `riscv64guest_layout` in the helper file must agree with the SP, FP, and PC offsets used here.
- Special instruction support integrates Valgrind client requests, no-redirection calls, and IR injection into ordinary guest instruction streams.
- `vex_traceflags` output through `DIP`/`DIS` provides front-end disassembly diagnostics.
- `abiinfo->guest__use_fallback_LLSC` integrates translation with target/host atomic capability and fallback semantics.

## Risks

- `getFReg32` and `putFReg32` depend on a little-endian host and manipulate 64-bit FP register storage for NaN boxing. The top-level host-endianness assertion protects this, but changes to guest-state layout or host support could break it.
- Floating-point flag correctness depends on external helpers. On non-RISC-V hosts those helpers currently return zero, so the IR result may be correct while guest-visible `fflags` are not.
- Unsupported or intentionally skipped instructions fall through to `Ijk_NoDecode`; for example, `MULHSU` is explicitly not handled.
- Atomic fallback uses guest LLSC bookkeeping fields and CAS. Wrong size handling, stale fallback state, or memory-model mismatch would be high-impact for concurrent programs.
- Rounding-mode mapping has compact runtime bit manipulation for dynamic rounding. Mistakes there affect many FP operations at once.
- Instruction decoding uses many manual bit slices and immediate reconstructions. Off-by-one bit positions would produce plausible but wrong IR.
- AMO retry uses an exit back to the same instruction address when CAS fails. Incorrect PC or exit condition would cause missed retries or infinite loops.
- Special instruction preamble detection reads 20 bytes from `guest_instr`; callers must ensure enough accessible bytes for the translation window.
- CSR support is limited to `fflags`, `frm`, and `fcsr`; other CSR encodings are treated as invalid by this decoder.

## Test/Build Signals

- Compile-time signals include successful resolution of all VEX IR constructors, RISC-V helper declarations, and guest-state field offsets.
- Decoder tests should cover successful translation and `Ijk_NoDecode` for compressed, base integer, multiply/divide, atomic, single/double FP, CSR, and invalid encodings.
- Control-flow tests should verify PC updates, branch exits, call/return jump kinds, `ecall`, `ebreak`, and Valgrind special instructions.
- Floating-point tests should compare result registers plus `fcsr` flag accumulation for rounding modes, conversions, comparisons, min/max, fused operations, and `fclass`.
- Atomic tests should exercise both `IRStmt_LLSC` and fallback CAS paths, including acquire/release fences and retry behavior.
- Trace-mode tests or manual diagnostics can inspect `DIP` output for instruction naming and operand formatting.
- Build/test on a little-endian host is required by the current implementation; the top-level assertion catches mismatched host endianness during translation.
