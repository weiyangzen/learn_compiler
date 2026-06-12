# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF549.h

## Purpose

`defBF549.h` is the symbolic hardware-definition header for the ADSP-BF549 Blackfin processor. It gives firmware, libgloss board support code, startup code, and low-level drivers named constants for BF549 memory-mapped registers and bit fields that are not fully covered by the shared BF54x base header.

## Important APIs and Data Structures

- The public API is entirely macro based. Register names such as `TIMER8_CONFIG`, `SPORT0_TCR1`, `EPPI0_STATUS`, `UART2_DLL`, `TWI1_CLKDIV`, `SPI2_CTL`, `MXVR_CONFIG`, `CAN1_MC1`, `ATAPI_CONTROL`, `SDH_COMMAND`, `USB_FADDR`, `KPAD_CTL`, and `PIXC_CTL` expand to fixed MMR addresses.
- The file defines BF549-specific peripheral register blocks for timers 8-10, SPORT0, EPPI0, UART2, TWI1, SPI2, MXVR, CAN controller 1 including acceptance masks and all 32 mailbox data blocks, ATAPI, SDH, HOST port, USB/OTG/PHY/endpoint/DMA channels, keypad, and pixel compositor registers.
- Bit-mask macros cover control and status fields for PIXC, HOST, MXVR, keypad, SDH, ATAPI, timer group 1, USB global/endpoint/DMA registers, and related peripherals. Many single-bit masks have paired zero-valued `n...` forms for enable/disable-style composition.
- Multi-bit and helper macros at the end include MXVR buffer offsets such as `CMRB_STRIDE`, `CMTB_DATA_OFFSET`, `APRB_STRIDE`, `APTB_DATA_OFFSET`, and `RRDB_WADDR_OFFSET`, plus field builders such as `SET_MSB(x)`, `DONEX(x)`, `HDONEX(x)`, `DONEENX(x)`, `HDONEENX(x)`, `SET_CDRSHPSEL(x)`, `SET_CDRCPSEL(x)`, and `SET_FMCPSEL(x)`.
- `_MISRA_RULES` changes compiler diagnostics and selected literal suffixes in function-like macros so the same header can be used in stricter MISRA-oriented builds.

## Control Flow

There is no runtime control flow. The preprocessor opens an include guard, includes the core Blackfin definitions from `def_LPBlackfin.h`, optionally suppresses MISRA diagnostics, includes common BF54x definitions from `defBF54x_base.h`, and then publishes a flat register and bit-mask vocabulary. Runtime behavior only appears in consuming code that uses these constants to read, write, or compose memory-mapped register values.

## Dependencies

- `def_LPBlackfin.h` supplies common low-power Blackfin core registers and bit definitions.
- `defBF54x_base.h` supplies common ADSP-BF54x register and bit definitions; this file layers BF549-specific additions on top.
- `_MISRA_RULES` is a compile-time switch for diagnostic pragmas and unsigned constants in selected macros.
- The constants assume a Blackfin/newlib low-level environment where absolute `0xffc...` values are valid peripheral MMR addresses and consuming code supplies volatile access semantics.

## Integration Points

`defBF549.h` is the numeric register-map source used by BF549 assembly or C code that works directly with MMR address constants. It also underpins higher-level pointer-style wrappers such as the matching `cdefBF549.h` and derivative wrappers such as `defBF549M.h`. The header integrates with the BF54x family by defining only the BF549-specific deltas while relying on `defBF54x_base.h` for shared register definitions.

## Risks

- The macros form a hardware ABI. A wrong address, field mask, or register name can silently send low-level code to the wrong MMR.
- Macro-only APIs provide no type checking, access-width checking, volatile semantics, or sequencing guarantees.
- Dense repeated regions, especially CAN1 mailbox registers, MXVR allocation/routing/channel tables, USB endpoints, and USB DMA channels, are vulnerable to copy/paste drift.
- Several comments are inherited hardware-descriptor text and may contain legacy wording or ambiguous descriptions, so numeric values and silicon documentation should remain the authority during maintenance.
- BF549-specific definitions are unsafe for other BF54x derivatives unless included through the correct target-selection path or through a derivative wrapper that intentionally aliases BF549.

## Test and Build Signals

The primary build signal is successful preprocessing and compilation of BF549-targeted code that includes `defBF549.h` directly or through platform headers after `def_LPBlackfin.h` and `defBF54x_base.h` are available. Useful regression checks should compile representative uses of address macros, single-bit masks, multi-bit field masks, and function-like setters with and without `_MISRA_RULES`. Hardware or simulator smoke tests should exercise timer group 1, UART2/TWI1/SPI2 setup, MXVR configuration and interrupts, CAN1 mailbox access, SDH/ATAPI/USB programming, keypad status, and PIXC configuration to confirm the symbolic constants hit the intended MMRs.
