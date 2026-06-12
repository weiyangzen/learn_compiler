# Research: sources/valgrind/VEX/priv/mips_defs.h

## Purpose
`mips_defs.h` provides shared declarations and inline helpers for MIPS guest instruction decoding and IR generation. It gives MIPS translator code concise constructors for IR expressions/statements, sign-extension helpers, register/accumulator access declarations, and field extractors for MIPS and MIPS DSP instruction words.

## Important APIs/Data Structures
- Translator globals declared here are `irsb`, `mode64`, and `guest_code`.
- `disDSPInstr_MIPS_WRK` decodes MIPS DSP ASE instructions.
- `DIP` emits front-end trace output when `VEX_TRACE_FE` is set.
- IR helpers include `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkexpr`, `unop`, `binop`, `triop`, `qop`, `load`, `stmt`, `assign`, `store`, and `newTemp`.
- Sign-extension helpers cover 9, 10, 16, 18, 19, 23, 26, and 32-bit source widths.
- Register/control helpers include `getIReg`, `putIReg`, `getAcc`, `getDSPControl`, `mkNarrowTo32`, `putLO`, `putHI`, and `accumulatorGuestRegOffset`.
- Field extractors include opcode, GPR/FPR fields, immediates, shift/rotate fields, condition fields, DSP accumulator fields, and DSP control masks.

## Control Flow
The header itself is inline helper code. Decoders call bitfield extractors on the raw 32-bit instruction, build IR using constructor wrappers, emit statements into the global `irsb`, and select load/store endianness through `_MIPSEL` or `_MIPSEB`. Trace output flows through `DIP` into `vex_printf`.

## Dependencies
It depends on `libvex_basictypes.h`, `libvex_ir.h`, and `libvex.h`, and indirectly on `main_globals.h`/`main_util.h` symbols for `vex_traceflags`, `VEX_TRACE_FE`, `vex_printf`, and `vassert` through includers. Endianness behavior depends on compile-time `_MIPSEL` or `_MIPSEB`.

## Integration Points
MIPS front-end files use this header to share translator state and avoid duplicating IR construction logic. DSP decoding integrates through `guest_mipsdsp_toIR.c` via `disDSPInstr_MIPS_WRK`, accumulator helpers, and DSP control helpers. `main_main.c` dispatches MIPS guests to `disInstr_MIPS`, which is expected to set the globals described here.

## Risks
The helper API relies on mutable global translator state, so nested or concurrent MIPS decoding would be unsafe. If neither `_MIPSEL` nor `_MIPSEB` is defined, `load` can return `NULL` and `store` emits nothing. Bitfield helpers must exactly match MIPS encoding; small mask/shift errors silently produce wrong IR. Sign-extension helpers use shifts through signed types and should be reviewed if host integer assumptions change.

## Test/Build Signals
Build signals include both little-endian and big-endian MIPS configurations compiling cleanly. Runtime signals include front-end trace output matching decoded operands, IR sanity checks after MIPS decoding, targeted tests for DSP accumulator instructions, and operand extraction tests for representative R/I/J/FPU/DSP encodings.
