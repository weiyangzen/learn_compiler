# Research: sources/valgrind/VEX/priv/host_arm_defs.c

## Purpose

`host_arm_defs.c` implements the ARM host-instruction model declared by `host_arm_defs.h` for Valgrind VEX's 32-bit ARM backend. It builds the real-register universe, constructs and pretty-prints ARM/VFP/NEON operands and instructions, exposes register-allocation callbacks, generates spill/reload/move instructions, emits binary ARM instructions into a code buffer, and supports runtime patching for direct chaining and profiling counters.

The implementation is deliberately low level: most instruction emission is handwritten bit construction using local nibble-building macros and fixed ARM encodings. It assumes `mode64 == False`, little-endian patching for chaining/profiling, and a 32-bit pointer model for profiling patch points.

## Important APIs/Data Structures

- `getRRegUniverse_ARM()` initializes the ARM real-register universe once. Allocatable integer registers are `r4`, `r5`, `r6`, `r7`, `r10`, `r11`, then caller-save `r0`-`r3` and `r9`; `r8`, `r12`, `r13`, `r14`, `r15`, and `q13`-`q15` are present but unavailable to allocation. Allocatable FP/vector registers include `d8`-`d12`, `s26`-`s30`, and `q8`-`q12`.
- Constructor families allocate VEX-owned objects with `LibVEX_Alloc_inline`: `ARMAMode1_*`, `ARMAMode2_*`, `mkARMAModeV`, `mkARMAModeN_*`, `ARMRI84_*`, `ARMRI5_*`, `ARMNImm_TI`, `mkARMNRS`, and many `ARMInstr_*` functions.
- Pretty-printer functions include `ppHRegARM`, `showARMCondCode`, operation-name helpers, operand printers, and `ppARMInstr`.
- Register-allocation integration is centered on `getRegUsage_ARMInstr`, `mapRegs_ARMInstr`, `genSpill_ARM`, `genReload_ARM`, and `genMove_ARM`.
- Emission and patching are centered on `emit_ARMInstr`, `evCheckSzB_ARM`, `chainXDirect_ARM`, `unchainXDirect_ARM`, and `patchProfInc_ARM`.
- Static helpers include register encoders (`iregEnc`, `dregEnc`, `fregEnc`, `qregEnc`), immediate encoders (`imm32_to_ireg`, `imm32_to_ireg_EXACTLY2`, `is_imm32_to_ireg_EXACTLY2`), `skeletal_RI84`, `skeletal_RI5`, and `do_load_or_store32`.

## Control Flow

The typical path starts in instruction selection outside this file, which creates `ARMInstr` values through constructors. The allocator asks `getRegUsage_ARMInstr` which registers are read, written, or represent move opportunities, then mutates virtual registers to real registers through `mapRegs_ARMInstr`. If allocation spills, `genSpill_ARM` and `genReload_ARM` synthesize ARM, VFP, or NEON load/store sequences using `r8` as the baseblock pointer and `r12` as a scratch register where needed.

After allocation, `emit_ARMInstr` switches on `ARMInstrTag` and appends one or more 32-bit ARM words to the caller-provided buffer. It sets `arm_hwcaps` from `archinfo_host->hwcaps` so immediate loading can choose ARMv7+ `movw`/`movt` sequences or older immediate-composition sequences. Most cases validate register classes and immediate ranges with `vassert`; unsupported or malformed combinations jump to `bad`, print the instruction, and panic.

Control-transfer instructions have extra structure. `ARMin_XDirect` emits a guest-PC update followed by a three-instruction patchable call sequence; `chainXDirect_ARM` later replaces that sequence with either a short branch or a long `movw`/`movt`/`bx` form, and `unchainXDirect_ARM` restores the chain-me call sequence. `ARMin_ProfInc` emits a fixed eight-instruction counter increment sequence with placeholder address `0x65556555`; `patchProfInc_ARM` validates that exact layout and patches in the counter address.

## Dependencies

This file includes `libvex_basictypes.h`, `libvex.h`, `libvex_trc_values.h`, `main_util.h`, `host_generic_regs.h`, and `host_arm_defs.h`. It relies heavily on generic VEX services and types: `HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `RetLoc`, `IRJumpKind`, `VexArchInfo`, `VexEndness`, `VexInvalRange`, `LibVEX_Alloc_inline`, `vassert`, `vpanic`, `vex_printf`, and trace constants such as `VEX_TRC_JMP_*`.

It depends on ARM architecture capability macros such as `VEX_ARM_ARCHLEVEL`, and on conventions shared with the instruction selector and dispatcher: `r8` is the guest-state/baseblock register, `r12` is a temporary, direct exits call dispatcher helpers, and assisted exits place trace values in `r8`.

## Integration Points

- The register allocator consumes `getRRegUniverse_ARM`, `getRegUsage_ARMInstr`, `mapRegs_ARMInstr`, `genSpill_ARM`, `genReload_ARM`, and `genMove_ARM`.
- The ARM instruction selector consumes the operand and instruction constructors to build backend instruction arrays.
- The code emitter consumes allocated `ARMInstr` objects through `emit_ARMInstr`.
- The dispatcher/chaining layer consumes `chainXDirect_ARM` and `unchainXDirect_ARM` to patch emitted direct exits in place.
- Profiling support consumes `ARMin_ProfInc` emission and `patchProfInc_ARM`.
- Pretty-print and diagnostics consume `ppHRegARM`, operand printers, operation-name helpers, and `ppARMInstr`.

## Risks

- `getRRegUniverse_ARM()` uses static lazy initialization and comments that it is not thread-safe.
- `ARMAMode1_RRS` and `ARMAMode2_RR` are constructible and printable, but register-usage/remap support is commented out and emission rejects those register-index forms. Any producer that uses these modes in allocatable paths can panic or produce unsupported instructions.
- `ARMin_NBinary` has an explicit TODO noting that some NEON binary operations also read `dst`, but `getRegUsage_ARMInstr` does not model that. This can cause allocator correctness problems if such instructions require destination-as-source semantics.
- Some declared/printable directions are not fully emitted. For example, `ARMin_FPSCR` supports `toFPSCR` emission, while the FPSCR-to-integer direction falls through to `bad`.
- Runtime patching relies on exact instruction counts and encodings. Changes to `ARMin_XDirect`, `imm32_to_ireg_EXACTLY2`, or `ARMin_ProfInc` can silently break chaining/profiling unless the corresponding validators are updated.
- `chainXDirect_ARM` uses a static `shortCTR` and comments on thread-safety concerns.
- `patchProfInc_ARM` asserts `sizeof(ULong*) == 4`, so this implementation is tied to a 32-bit ARM host model.
- `emit_ARMInstr` asserts each emitted instruction sequence fits in 32 bytes; new cases or architecture-level variations must preserve that contract or increase the caller buffer contract.

## Test/Build Signals

Build-time signals are ordinary C compilation of this backend with the header declarations in sync. The switch-heavy structure makes missing enum handling visible as compile warnings only if the toolchain enables them; otherwise unsupported cases are mostly detected at runtime via `vassert`/`vpanic`.

Runtime self-checks are significant. `emit_ARMInstr` validates buffer alignment, mode, immediate ranges, register classes, and maximum emitted size. `ARMin_EvCheck` cross-checks its emitted byte count against `evCheckSzB_ARM()`. Chaining and profiling patch functions validate the exact instruction sequences they expect before patching.

Useful behavioral tests would exercise allocation and emission for integer, VFP, and NEON instruction tags; direct exit chain/unchain round trips in little-endian mode; profiler counter patching; spill/reload sequences for `HRcInt32`, `HRcFlt32`, `HRcFlt64`, and `HRcVec128`; and negative tests for unsupported register-index addressing forms.
