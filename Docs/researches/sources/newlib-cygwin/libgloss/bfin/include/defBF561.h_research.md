# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF561.h

## Purpose

`defBF561.h` is the ADSP-BF561 chip-specific Blackfin hardware definition header. It gives C and assembly code symbolic names for the BF561 system memory-mapped registers and for the bit fields used to configure those registers. The file is not executable logic; it is a compile-time contract between low-level firmware, startup code, board support code, and the BF561 hardware manual.

The header covers a dual-core BF561 device. It defines common clock/reset registers, separate system interrupt controller and watchdog blocks for core A and core B, one UART, one SPI controller, timer groups, programmable flag ports, SPORT interfaces, PPI interfaces, external memory controller registers, multiple DMA controller regions, memory DMA streams, internal memory DMA streams, and the masks/macros needed to configure those peripherals.

## Important APIs/Data Structures

The public API is entirely preprocessor macros:

- Include guard `_DEF_BF561_H` prevents duplicate definitions.
- A chip guard emits `#warning defBF561.h should only be included for BF561 chip.` unless `__ADSPBF561__` is defined.
- Register address macros map symbolic names to fixed MMR addresses, for example `PLL_CTL`, `SICA_IMASK0`, `SICB_IMASK0`, `WDOGA_CTL`, `WDOGB_CTL`, `UART_THR`, `SPI_CTL`, `TIMER0_CONFIG`, `FIO0_FLAG_D`, `SPORT0_TCR1`, `EBIU_AMGCTL`, `PPI0_CONTROL`, `DMA1_0_CONFIG`, `DMA2_0_CONFIG`, and `IMDMA_D0_CONFIG`.
- Bit mask macros name individual fields and enumerated values, including PLL/reset masks, watchdog modes, UART line/status bits, SPORT frame/control bits, PPI configuration/status bits, DMA configuration/status bits, timer status/configuration bits, programmable flag masks, SPI control/status bits, asynchronous memory timing fields, and SDRAM controller fields.
- Field-building macros such as `SET_MSEL(x)`, `SET_SSEL(x)`, `Peripheral_IVG(Per_number, IVG_number)`, `SIC_MASK(x)`, `SIC_UNMASK(x)`, `IWR_ENABLE(x)`, `IWR_DISABLE(x)`, `WDEV(x)`, `WLS(x)`, `DLEN(x)`, and `ERR_TYP(x)` deposit caller-provided values into hardware bit fields.
- Compatibility aliases preserve older source expectations, such as `SICA_IMASK`, `TOVL_ERR*`, watchdog legacy names, and several equivalent reset/watchdog terms.

There are no C structs, functions, typedefs, or storage definitions. Consumers normally combine these macros with pointer/register access helpers supplied by the Blackfin runtime headers.

## Control Flow

Runtime control flow is absent. The only flow is preprocessor flow:

1. The include guard admits the file once.
2. A chip-selection warning checks `__ADSPBF561__`.
3. `<def_LPBlackfin.h>` is included to provide core Blackfin definitions shared outside this chip-specific system MMR map.
4. When `_MISRA_RULES` is defined, the file suppresses selected diagnostics, includes `<stdint.h>`, and uses unsigned or fixed-width constants in some macros.
5. Register addresses are declared first, grouped by hardware block.
6. Bit masks and field macros follow, grouped by the same peripheral families.
7. The optional MISRA diagnostic state is popped before the include guard closes.

The field macros do not preserve existing register contents. Several comments explicitly say they should be used as part of an OR when initializing fields, because left shifts or raw masks may overwrite lower-order bits if used carelessly.

## Dependencies

Direct dependencies:

- `<def_LPBlackfin.h>` for core Blackfin register and bit definitions.
- `<stdint.h>` only under `_MISRA_RULES`, allowing macros such as `SIC_MASK(x)` and `IWR_ENABLE(x)` to use `int32_t`/`uint32_t` casts.

Compile-time inputs:

- `__ADSPBF561__` controls the chip mismatch warning.
- `_MISRA_RULES` controls diagnostic pragmas and type-suffixed macro variants.

The file assumes a toolchain that tolerates Analog Devices style pragmas under `_MISRA_RULES` and a C preprocessor that accepts the large set of global macro names.

## Integration Points

This header integrates with BF561 board support, startup, boot, interrupt, peripheral, and low-level library code. Typical users include:

- Clock and power initialization code writing `PLL_CTL`, `PLL_DIV`, `VR_CTL`, and related masks.
- Reset and interrupt setup code configuring core A `SICA_*` and core B `SICB_*` registers.
- DMA setup code using `DMA1_*`, `DMA2_*`, `MDMA*`, and `IMDMA*` register address families plus `DMAEN`, `WNR`, `WDSIZE_*`, `FLOW`, `DMA_DONE`, and error masks.
- Peripheral drivers for UART, SPI, SPORT, PPI, timers, GPIO flags, and the EBIU/SDRAM controller.
- Legacy code that relies on compatibility names such as `SICA_IMASK` or deprecated watchdog/timer aliases.

The global macro namespace is the integration mechanism. Include ordering matters when another device header defines overlapping names such as `PLL_CTL`, `DMAEN`, `UART_*`, or `SPI_*`.

## Risks

- The header is chip-specific and only warns on the wrong target; it does not hard-fail. Including it for a non-BF561 build can still compile with incorrect addresses.
- Many names are generic (`PLL_CTL`, `DMAEN`, `PF0`, `SPIF`, `PORT_EN`) and can collide with other device headers or local code.
- Some macro comments and names preserve old behavior or misspellings, such as "depreciated" compatibility blocks and older aliases. Removing or renaming them could break existing sources.
- Field-building macros can silently truncate inputs. For example `SET_MSEL(x)`, `SET_SSEL(x)`, `WLS(x)`, and `DLEN(x)` mask only selected bits.
- Some interrupt aliases share values for paired DMA events, so code must understand the hardware grouping rather than assume one unique bit per symbolic name.
- Register addresses and timing masks encode hardware truth. Small numeric edits are high risk and may only fail on real BF561 hardware.
- The MISRA and non-MISRA branches must stay semantically equivalent; changing only one branch can produce target-dependent build or lint behavior.

## Test/Build Signals

Useful validation is mostly compile-time:

- Preprocess or compile a minimal BF561-targeted file with `__ADSPBF561__` defined and this header included; it should not emit the chip mismatch warning.
- Preprocess the same include under `_MISRA_RULES` to exercise the typed macro variants and diagnostic push/pop path.
- Compile representative low-level code that includes `<def_LPBlackfin.h>` before or through this header and references key families such as `SICA_IMASK0`, `DMA1_0_CONFIG`, `SPI_CTL`, `TIMER0_CONFIG`, and `EBIU_SDGCTL`.
- Check for duplicate macro warnings when this header is included with other Blackfin device headers; overlapping generic macro names are expected to be a major integration signal.
- Hardware or simulator tests, when available, should cover PLL setup, interrupt routing, DMA transfer completion/error status, timer status bits, UART/SPI operation, and SDRAM/EBIU initialization because those are the highest-impact address and mask groups.
