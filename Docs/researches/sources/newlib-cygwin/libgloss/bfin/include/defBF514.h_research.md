# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF514.h

## Purpose

`defBF514.h` is the processor-specific memory-mapped register definition header for the ADSP-BF514 Blackfin variant. It supplements the common low-power Blackfin and BF51x base headers with symbolic addresses and bit masks for the BF514-specific RSI/SDH controller register block.

The file is intended for C and assembly code that accesses hardware registers directly. It provides constants only; it does not define functions, storage, or executable logic.

## Important APIs and Data Structures

- Include guard: `_DEF_BF514_H`.
- Required shared headers: `<def_LPBlackfin.h>` for core registers and bit definitions, and `<defBF51x_base.h>` for common ADSP-BF51x system/MMR definitions.
- RSI register address macros cover power, clock, command, response, data, status, interrupt mask, FIFO, exception, configuration, read-wait, and peripheral-ID registers from `0xFFC03800` through `0xFFC038DC`.
- Backward-compatible SDH aliases map older names such as `SDH_PWR_CTL`, `SDH_CLK_CTL`, `SDH_COMMAND`, `SDH_STATUS`, `SDH_FIFO`, and `SDH_CFG` to the newer `RSI_*` register macros.
- RSI command/data control masks include `PWR_ON`, `RSI_CMD_OD`, `CLKDIV`, `CLK_EN`, `PWR_SV_EN`, `CLKDIV_BYPASS`, `BUS_MODE`, `CMD_IDX`, `CMD_RSP_EN`, `CMD_LRSP_EN`, `CMD_INT_EN`, `CMD_PEND_EN`, `CMD_EN`, `DATA_EN`, `DATA_DIR`, `DATA_MODE`, `DATA_DMA_EN`, `DATA_BLK_LGTH`, `CEATA_EN`, and `CEATA_CCS_EN`.
- RSI status, clear, and interrupt-mask bits include CRC failures, command/data timeouts, FIFO state, active transfer state, command response/sent state, data end/block end, underrun/overrun, and ready/empty/full indicators.
- Exception/configuration masks include `SDIO_INT_DET`, `SD_CARD_DET`, `CEATA_INT_DET`, matching mask bits, `RSI_CLK_EN`, `SDIO4_EN`, `MW_EN`, `RSI_RST`, data-line pull controls, `SDIO_RWR`, and `RSI_PID`.

## Control Flow

There is no runtime control flow. Compilation flows through the include guard, includes the common Blackfin headers, optionally pushes MISRA diagnostics and suppresses macro-related warnings, defines BF514-specific register addresses and masks, then optionally restores diagnostics.

Driver control flow that uses this header is implicit: software configures RSI power and clock registers, writes command arguments and command bits, checks response and status registers, configures data transfer and FIFO/DMA behavior, clears status through `RSI_STATUSCL`, and enables interrupt delivery through `RSI_MASK0` or `RSI_MASK1`.

## Dependencies

The header depends on the common Blackfin register namespace from `def_LPBlackfin.h` and shared BF51x register definitions from `defBF51x_base.h`. It also assumes the compiler accepts Analog Devices-style diagnostic pragmas when `_MISRA_RULES` is defined.

The constants depend on the BF514 hardware memory map. They are meaningful only for code built for a processor where the RSI/SDH block is present at the specified MMR addresses.

## Integration Points

This file integrates with low-level board support, boot, runtime, and device driver code that includes chip-specific Blackfin headers to access MMRs symbolically. The SDH compatibility aliases allow older SD-card host code to keep compiling while using the same register addresses as the RSI naming.

It also integrates with the broader BF51x header family by adding only definitions not supplied by `defBF51x_base.h`, avoiding duplication of shared core and peripheral definitions.

## Risks

Because the file exposes raw hardware addresses, incorrect values would cause direct reads or writes to the wrong MMRs. The legacy `SDH_*` and `n*` aliases preserve source compatibility but increase macro namespace pressure and can hide whether code is using current or older naming.

Several masks are fields rather than single-bit toggles, such as `CLKDIV`, `BUS_MODE`, `CMD_IDX`, `DATA_BLK_LGTH`, and `FIFO_COUNT`; users must preserve unrelated bits when updating registers. The `n*` macros mostly expand to zero and should not be treated as complements suitable for clearing bits. The disabled `TBD` block and unusual `ROD_CTL`/`nROD_CTL` values signal compatibility artifacts that should be handled conservatively.

## Test and Build Signals

Build signals include successful preprocessing and compilation of BF514-targeted code including this header alone after the common Blackfin headers, both with and without `_MISRA_RULES`. Compatibility builds should also compile code that still uses the legacy `SDH_*` register names.

Hardware or simulator signals include correct RSI/SDH initialization, command response handling, data transfer completion, FIFO readiness behavior, status clear operation through `RSI_STATUSCL`, SD-card/SDIO/CE-ATA exception reporting, and no register access faults at the declared MMR addresses.
