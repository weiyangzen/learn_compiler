# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF516.h

## Purpose

`defBF516.h` is the processor-specific memory-mapped register definition header for the ADSP-BF516 Blackfin variant. It extends the common low-power Blackfin and BF51x base definitions with BF516 Ethernet MAC and RSI/SDH controller register addresses, bit masks, field-deposit macros, and legacy compatibility aliases.

The file is a compile-time hardware interface. It contains preprocessor constants and function-like macros only, with no runtime functions or data objects.

## Important APIs and Data Structures

- Include guard: `_DEF_BF516_H`.
- Required shared headers: `<def_LPBlackfin.h>` and `<defBF51x_base.h>`.
- MISRA handling suppresses macro-shape warnings for rule 19.4 and function-like macro warnings for rule 19.7 when `_MISRA_RULES` is defined.
- EMAC address macros define the 10/100 Ethernet controller register block at `0xFFC03000` through `0xFFC031FF`, including operating mode, MAC address, multicast hash, station management, flow control, VLAN, wake-up filters, system control/status, RX/TX frame status, MMC interrupt registers, and RX/TX statistic counters.
- IEEE-style statistic aliases map readable names such as `FramesReceivedOK`, `FrameCheckSequenceErrors`, `OctetsTransmittedOK`, and `TxAbortedFrames` to EMAC counter registers.
- EMAC operation and status masks cover receiver/transmitter enable, address filtering, promiscuous/broadcast behavior, automatic padding/CRC behavior, retry/backoff behavior, RMII/MII mode, speed, duplex, loopback, PHY and MMC interrupts, RX/TX DMA errors, and wake detection.
- Function-like EMAC field macros include `SET_REGAD`, `SET_PHYAD`, `SET_FLCPAUSE`, `SET_WF0_OFF` through `SET_WF3_OFF`, `SET_WF_OFFS`, `SET_WF0_CRC` through `SET_WF3_CRC`, and `SET_MDCDIV`.
- RSI/SDH register and mask definitions mirror the BF51x removable-storage interface: `RSI_PWR_CONTROL`, `RSI_CLK_CONTROL`, command/response/data/status/FIFO/exception/configuration registers, plus legacy `SDH_*` aliases and status/mask/configuration bits.
- PTP bit masks for `EMAC_PTP_CTL`, `EMAC_PTP_IE`, and `EMAC_PTP_ISTAT` are present, but this BF516 header does not define corresponding BF518-style `EMAC_PTP_*` register address macros.

## Control Flow

There is no executable control flow. Preprocessing enters the include guard, imports the common Blackfin headers, optionally suppresses MISRA diagnostics, then emits EMAC address definitions, EMAC bit masks and field macros, RSI/SDH address definitions, RSI/SDH masks, and a matching MISRA diagnostic pop.

The intended driver control flow is represented by the macro groupings. Ethernet code programs `EMAC_OPMODE`, station-management fields, flow-control fields, wake-up filters, system control, RX/TX status interrupt enables, and MMC counters. RSI/SDH code follows the storage-controller sequence of enabling power/clock, sending commands, configuring data transfer and DMA/FIFO use, polling or masking status bits, clearing latched status, and handling exception/status detection.

## Dependencies

The header depends on common Blackfin core and BF51x definitions from the included headers and on the BF516 hardware memory map. The field macros rely on C preprocessor expression substitution and assume callers OR their shifted field values into a wider register initialization value.

When `_MISRA_RULES` is defined, several field macros use unsigned masks such as `0x1Fu`, `0xFFFFu`, and `0x3Fu`; otherwise they use plain integer constants. Code consuming these macros must be prepared for both forms to produce equivalent register values.

## Integration Points

This file integrates BF516-specific peripheral definitions into libgloss/newlib low-level Blackfin support. It is used by board support packages, startup/runtime code, and device drivers that need named MMR addresses instead of literals.

The Ethernet section integrates with MAC drivers, PHY station-management code, wake-on-LAN configuration, RX/TX frame-status interrupt handling, and statistics collection. The RSI/SDH section integrates with removable media, SDIO, CE-ATA, and DMA/FIFO transfer paths. Legacy SDH and IEEE counter aliases are source compatibility points for older code.

## Risks

The header defines a large global macro namespace with short names such as `RE`, `TE`, `LB`, `PR`, `RX_OK`, `TX_OK`, and `STADATA`, which can collide with unrelated code. Register field macros shift masked values into position; using them as dynamic modifiers without preserving lower-order bits can destroy unrelated fields, as the in-file warning notes.

Some macros represent masks for multi-bit fields rather than complete values, so callers must combine them correctly with enumerated alternatives such as `BOLMT_10`, `BOLMT_8`, `BOLMT_4`, and `BOLMT_1`. `TX_DMAU` and `TX_MACE` intentionally share bit value `0x00000010` for different TX status contexts, so code must apply them to the correct register type. The presence of PTP bit masks without PTP register addresses in this header is a portability hazard for code shared with BF518.

## Test and Build Signals

Build signals include successful preprocessing of BF516 Ethernet and RSI drivers, clean compilation with `_MISRA_RULES` both enabled and disabled, and continued compilation of code using legacy `SDH_*` names and IEEE-style counter aliases.

Runtime or hardware-facing signals include correct EMAC register programming at the `0xFFC03000` block, successful PHY station-management transactions using `SET_REGAD` and `SET_PHYAD`, expected RX/TX status and interrupt bits, accurate MMC counter reads, working wake-up filter programming through offset/CRC macros, and functional RSI command/data/status/FIFO behavior at the `0xFFC03800` block.
