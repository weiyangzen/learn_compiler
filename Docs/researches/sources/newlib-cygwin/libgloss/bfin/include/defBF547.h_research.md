# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF547.h

## Purpose

`defBF547.h` is the ADSP-BF547-specific hardware definition header. It extends the core Blackfin and shared BF54x register definitions with BF547-specific memory-mapped register addresses and bit masks.

The file supports low-level firmware and peripheral drivers that need direct symbolic access to BF547 timers, serial/media interfaces, storage interfaces, USB, keypad, host port, and pixel compositor hardware. It defines a compile-time register map and does not perform runtime hardware access by itself.

## Important APIs/Data Structures

The header exposes only preprocessor macros:

- Include guard `_DEF_BF547_H`.
- Required includes `<def_LPBlackfin.h>` and `<defBF54x_base.h>`.
- Optional `_MISRA_RULES` diagnostic push/pop handling around macro definitions.
- Timer 8 through 10 address macros and timer group enable/disable/status macros.
- SPORT0 register address macros for transmit/receive configuration, clock/frame-sync dividers, data, status, current channel, and multichannel transmit/receive select registers.
- EPPI0 address macros for status, timing geometry, control, frame-sync/video timing aliases, and clipping.
- UART2 address macros for divisor latches, global/line/modem control, line/modem status, scratch, interrupt enable set/clear, transmit hold, and receive buffer registers.
- TWI1 and SPI2 address macros for the second TWI and SPI blocks.
- ATAPI and SDH register address macros for storage command, status, timing, FIFO, interrupt, and configuration paths.
- Host port address macros and a broad USB register map covering global control, packet control, endpoint FIFOs, OTG/VBUS/PHY controls, non-indexed endpoint blocks, and USB DMA channels 0 through 7.
- Keypad and PIXC register address macros.
- Bit masks for PIXC, host port, keypad, SDH, ATAPI, timer group, and USB register groups. Keypad helper macros provide masked field values for row/column enable, prescale, debounce scale, and column driver scale.

## Control Flow

The header's control flow is preprocessing:

1. `_DEF_BF547_H` prevents repeated inclusion.
2. Core symbols are imported from `def_LPBlackfin.h`.
3. Shared BF54x symbols are imported from `defBF54x_base.h`.
4. If `_MISRA_RULES` is set, ADI diagnostic pragmas suppress selected macro-related warnings.
5. BF547-specific register address groups are defined.
6. BF547-specific bit masks and field helper macros are defined.
7. MISRA diagnostics are restored with `#pragma diag(pop)` when applicable.

There are no runtime functions, branches, loops, variables, or direct register accesses in this file.

## Dependencies

`defBF547.h` depends directly on `def_LPBlackfin.h` and `defBF54x_base.h`. It also depends on compiler support for `#pragma diag(...)` when `_MISRA_RULES` is enabled.

The file assumes consumers use suitable volatile access mechanisms elsewhere. It supplies numeric register addresses and bit constants, not typed pointer objects.

## Integration Points

This header is the BF547-specific address and bit-mask layer for board support packages, startup code, interrupt code, and peripheral drivers. It is also reused by `defBF547M.h` for BF547M target builds.

Important integration surfaces include:

- Timer services using timer 8 to 10 and timer group 1 status bits.
- Audio/serial data code using SPORT0 definitions.
- Video/camera/display code using EPPI0 and PIXC definitions.
- UART, TWI, and SPI drivers using the UART2, TWI1, and SPI2 maps.
- Storage drivers using ATAPI and SDH definitions.
- USB host/device/OTG drivers using endpoint, FIFO, VBUS, PHY, and DMA definitions.
- Keypad and host data port drivers using `KPAD_*` and `HOST_*` macros.

## Risks

- The header combines many peripheral blocks and over one thousand macro definitions; duplicate names, generic names, or unintended collisions are realistic risks in large firmware builds.
- USB register aliases and host/device-specific meanings require careful driver use, especially for indexed versus non-indexed endpoint registers.
- Field helper macros only construct masked values. They do not preserve unrelated register bits, enforce value ranges beyond masking, or perform volatile access.
- Some comments identify USB PHY-related registers as ADI-only, so application code should avoid depending on them as stable abstractions.
- EPPI0 bit masks are expected from the common base header, so integration depends on correct transitive inclusion of `defBF54x_base.h`.
- The BF547M wrapper aliases this file wholesale; any BF547M silicon differences would not be represented.

## Test/Build Signals

Compile-time signals include successful BF547 preprocessing with and without `_MISRA_RULES`, plus representative references to `SPORT0_TCR1`, `EPPI0_CONTROL`, `UART2_LCR`, `TWI1_CONTROL`, `SPI2_CTL`, `ATAPI_CONTROL`, `SDH_COMMAND`, `HOST_CONTROL`, `USB_FADDR`, `USB_DMA0CONTROL`, `KPAD_CTL`, and `PIXC_CTL`.

Runtime confidence comes from peripheral-specific validation on BF547 hardware or an accurate simulator: timer interrupt tests, SPORT0 transfer tests, EPPI0/PIXC video-path tests, UART2/TWI1/SPI2 communication tests, ATAPI and SDH transfer tests, USB enumeration and DMA transfer tests, keypad debounce/interrupt tests, and host port handshaking tests.
