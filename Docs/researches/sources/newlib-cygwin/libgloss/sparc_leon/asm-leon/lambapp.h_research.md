# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/lambapp.h

## Purpose
- Describes AMBA Plug & Play configuration records and bit-extraction helpers for LEON bus discovery.

## Important APIs/Data Structures
- Defines AHB/APB config constants, `struct ambapp_pnp_ahb`, `struct ambapp_pnp_apb`, vendor/device/version/IRQ macros, memory-bar decoding macros, and AMBA address type constants.

## Control Flow
- The header encodes no flow; callers read configuration words and use the macros to derive vendor, device, base, mask, and IRQ fields.

## Dependencies
- Depends on the AMBA PnP word format and is paired with `lambapp_devs.h` device IDs and scanning routines such as `busscan.S`.

## Integration Points
- Feeds early board discovery for UART, timer, IRQMP, and other APB/AHB devices used by `lcpuinit.S` and runtime init.

## Risks
- Bit-field formulas are hardware-contract code; small shift or mask changes silently mis-detect devices or map invalid register bases.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
