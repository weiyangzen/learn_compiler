# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF533.h

## Purpose

`cdefBF533.h` is a compatibility wrapper for ADSP-BF533. It reuses the BF532 register pointer map instead of defining its own register macros.

## Important APIs/Data Structures

The wrapper's only functional content is `#include <cdefBF532.h>` inside the `_CDEFBF533_H` include guard. It contributes no independent `p...` pointer macros or data structures. Consumers get the BF532-compatible surface: clock, SIC, watchdog, RTC, UART, SPI, timers, FIO, SPORT, EBIU, DMA/MDMA, and PPI pointer macros.

## Control Flow

Only preprocessing control flow exists: guard, include, and guard close. Runtime behavior is absent.

## Dependencies

The file depends directly on `cdefBF532.h` and inherits its dependency chain: `defBF532.h`, `cdef_LPBlackfin.h`, and `ccblkfn.h`. It also inherits any target warning and `_PTR_TO_VOL_VOID_PTR` behavior from the BF532 header.

## Integration Points

BF533-specific source can include `cdefBF533.h` and receive a shared BF532-compatible register map. This preserves a chip-specific include name while avoiding duplication of the BF532 macro block.

## Risks

The wrapper does not include a BF533-specific `defBF533.h`; correctness depends on BF533 being compatible with the BF532 register definitions for this library. Diagnostics and symbol names may refer to BF532, which can be confusing during build troubleshooting. Any bug or type mismatch in `cdefBF532.h` affects BF533 users directly.

## Test/Build Signals

A focused compile test should include `cdefBF533.h` and reference macros defined by `cdefBF532.h`, such as `pSIC_IMASK`, `pSPI_CTL`, `pSPORT0_TX16`, and `pDMA7_IRQ_STATUS`. Expected signals are successful transitive inclusion and no missing address macros in the selected target configuration.
