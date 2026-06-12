# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF537.h

## Purpose

`cdefBF537.h` is the ADSP-BF537 register pointer header. It imports the BF534 common MMR pointer map and adds Ethernet MAC register pointer macros unique to the BF536/BF537 devices.

## Important APIs/Data Structures

The header includes `cdefBF534.h`, then `defBF537.h`, and defines `pEMAC_*` macros cast to `volatile unsigned long *`. The inherited API from `cdefBF534.h` covers clock, SIC, watchdog, RTC, UART, SPI, timers, GPIO, SPORT, EBIU, DMA, PPI, TWI, CAN, pin control, and handshake MDMA.

The local EMAC API covers operation mode, MAC address, hash filter, station management, flow control, VLAN, wake-up filter registers, system control/status, RX/TX status and sticky/IRQ-enable registers, MMC IRQ registers, RX statistic counters, and TX statistic counters.

## Control Flow

There is no runtime flow. Preprocessing includes the BF534 common map, includes BF537 address definitions, and then appends EMAC pointer macros before closing the include guard.

## Dependencies

The inherited common macros depend on `cdefBF534.h` and `defBF534.h`. The EMAC address names must be supplied by `defBF537.h`. Since `cdefBF536.h` includes this file, BF536 also depends on this same chain.

## Integration Points

BF537 and BF536 low-level Ethernet drivers include this header to get `pEMAC_*` while retaining the BF534-compatible peripheral map. The EMAC names are closely aligned with BF526/BF527, supporting shared Ethernet code across those families when the right chip header is selected.

## Risks

The include order means BF534 macros are defined before `defBF537.h` is included, so the shared map must remain address-compatible or already supplied correctly through `cdefBF534.h`. EMAC pointers are raw 32-bit volatile accesses with no guard against reserved counters or status-only registers. The local EMAC block is duplicated in related headers, which creates synchronization risk.

## Test/Build Signals

Preprocess or compile a BF537-targeted file that includes `cdefBF537.h` and references both inherited macros, such as `pTWI_CONTROL` and `pCAN_MB_DATA0(0)`, and local EMAC macros, such as `pEMAC_ADDRLO`, `pEMAC_MMC_CTL`, `pEMAC_RXC_LT128`, and `pEMAC_TXC_ABORT`. BF536 wrapper tests should include this header transitively through `cdefBF536.h`.
