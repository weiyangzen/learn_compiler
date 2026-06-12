# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF532.h

## Purpose

`cdefBF532.h` is the full ADSP-BF532-compatible register pointer map. It provides symbolic volatile pointer macros for core-adjacent and system MMR registers used by BF532 and by wrapper headers for BF531 and BF533.

## Important APIs/Data Structures

The header includes `defBF532.h`, `cdef_LPBlackfin.h`, and `ccblkfn.h`, defines `_PTR_TO_VOL_VOID_PTR`, and exports many `p...` macros. It uses `volatile unsigned short *`, `volatile unsigned long *`, signed short pointers for DMA modify fields, and `_PTR_TO_VOL_VOID_PTR` for descriptor/current/start address pointer registers.

Peripheral groups include clock/regulator control, system interrupt controller, watchdog, RTC, single UART, SPI, timers 0-2, FIO GPIO registers, SPORT0/SPORT1, asynchronous and SDRAM EBIU controls, DMA traffic controls with deprecated aliases, DMA0-DMA7 channels, memory DMA streams, and PPI registers.

## Control Flow

The header has inclusion-time behavior only. It warns if included for a non-`__ADSPLPBLACKFIN__` context, loads required core/address headers, defines pointer helper macros, and emits the register pointer macros. No functions or initialization routines are present.

## Dependencies

All address macros such as `PLL_CTL`, `UART_THR`, `DMA0_NEXT_DESC_PTR`, and `PPI_CONTROL` must come from `defBF532.h`. The core pointer and built-in mnemonic macro dependencies are `cdef_LPBlackfin.h` and `ccblkfn.h`. `_USE_LEGACY_CDEF_BEHAVIOUR` changes `_PTR_TO_VOL_VOID_PTR` from `void * volatile *` to `volatile void **`.

## Integration Points

`cdefBF531.h` and `cdefBF533.h` include this header directly, making it the shared implementation for the BF531/BF532/BF533 family in this set. Low-level drivers and runtime code use its `p...` macros for direct MMR access to timers, DMA, SPORT, PPI, UART, SPI, RTC, watchdog, and EBIU.

## Risks

The file is a wide macro namespace and can collide with other chip cdef headers if multiple device headers are included together. Some macros use `volatile long *` rather than explicit unsigned-long access for SPORT data, which may matter to consumers expecting signedness consistency. The non-LP target warning is preprocessor-only and does not prevent compilation. DMA pointer macro type changes under `_USE_LEGACY_CDEF_BEHAVIOUR` can alter source compatibility.

## Test/Build Signals

Build checks should include the header under the intended Blackfin target macro and reference representative pointer types from UART, timers, DMA descriptor registers, MDMA, SPORT, EBIU, and PPI. A separate preprocess check without the expected target macro should confirm the warning behavior remains intentional. Compatibility tests should cover code that includes `cdefBF531.h` or `cdefBF533.h` transitively.
