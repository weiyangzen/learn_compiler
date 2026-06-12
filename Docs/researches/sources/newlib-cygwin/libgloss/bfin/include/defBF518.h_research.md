# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF518.h

## Purpose

`defBF518.h` is the processor-specific memory-mapped register definition header for the ADSP-BF518 Blackfin variant. It provides BF518-only additions on top of the common low-power Blackfin and BF51x base definitions, chiefly the 10/100 EMAC register block with IEEE 1588 PTP support and the RSI/SDH controller block.

The file is a symbolic hardware map for compile-time use by low-level C or assembly. It does not implement executable routines.

## Important APIs and Data Structures

- Include guard: `_DEF_BF518_H`.
- Required shared headers: `<def_LPBlackfin.h>` and `<defBF51x_base.h>`.
- MISRA handling suppresses macro-form and function-like macro diagnostics when `_MISRA_RULES` is set.
- EMAC base register address macros cover operating mode, MAC address, multicast hash, station management, flow control, VLAN, wake-up filtering, system control/status, RX/TX status, MMC interrupt control, and RX/TX statistic counters.
- BF518-specific PTP register address macros define the IEEE 1588 block from `EMAC_PTP_CTL` at `0xffc030a0` through `EMAC_PTP_PPS_PERIOD` at `0xffc030f8`, including filter, addend, accumulator, offset, time, snapshot, alarm, capture ID, and PPS period/start registers.
- IEEE-style EMAC statistic aliases map standard counter names to the EMAC RX/TX counter register macros.
- EMAC bit masks and field macros cover operating mode, station management, flow control, wake-up filters, system status, RX/TX frame status, MMC counters, and PTP control/interrupt/status fields.
- Field-deposit macros include `SET_REGAD`, `SET_PHYAD`, `SET_FLCPAUSE`, wake-up filter offset and CRC setters, `SET_WF_OFFS`, and `SET_MDCDIV`, with unsigned-mask variants under `_MISRA_RULES`.
- RSI/SDH definitions cover the same removable-storage register block and masks as the BF514/BF516 family: power, clock, commands, responses, data control/count, status/status-clear, interrupt masks, FIFO, exception masks, configuration, read-wait, peripheral ID, and legacy `SDH_*` aliases.

## Control Flow

No runtime control flow is present. The preprocessor flow is include guard, common header inclusion, optional MISRA diagnostic suppression, BF518 EMAC address definitions, BF518 PTP address definitions, EMAC counter aliases, RSI/SDH address definitions, EMAC and PTP mask definitions, RSI/SDH masks, diagnostic restoration, and guard close.

The implied Ethernet driver flow is to configure `EMAC_OPMODE`, program station-management accesses through `EMAC_STAADD`/`EMAC_STADAT`, set flow control and wake filters, enable system and frame-status interrupts, monitor RX/TX status, and collect MMC counters. BF518 PTP-aware code additionally configures the PTP block, filter fields, frequency compensation, time registers, snapshots, alarms, capture IDs, and PPS generation. RSI/SDH driver flow follows power/clock setup, command issue, response/status handling, data transfer, status clear, and exception/mask handling.

## Dependencies

The header depends on `def_LPBlackfin.h` and `defBF51x_base.h` for the shared Blackfin register environment. Its constants assume the BF518 memory map, including the presence of an EMAC PTP sub-block in the `0xffc030a0` to `0xffc030f8` address range.

The field macros depend on callers combining shifted values correctly, usually by ORing them into a full register initialization value. The `_MISRA_RULES` path depends on compiler support for the diagnostic pragmas and yields unsigned masks for function-like macro calculations.

## Integration Points

This header integrates with BF518 board support, libgloss runtime code, network drivers, PHY management paths, statistics readers, wake-on-LAN setup, IEEE 1588/PTP timestamping code, and removable-storage drivers.

It is closely aligned with `defBF516.h`; the main integration distinction is that BF518 defines actual PTP register address macros in addition to the PTP bit masks. Code shared between BF516 and BF518 should gate PTP register access on the selected processor header rather than assuming the BF516 register map includes those addresses.

## Risks

The large global macro namespace includes very short EMAC names and generic status names that can collide with other headers. Multi-bit masks and field setters must be used carefully; the in-file disclaimer warns that left-shifted field macros can clear or overwrite lower-order bits if used as dynamic modifiers instead of initialization fragments.

PTP additions increase the chance of variant mix-ups with BF516, where PTP masks appear but PTP register address macros are absent. Some address constants in the PTP block use lowercase hex while the rest of the file mostly uses uppercase, which is semantically harmless but can complicate mechanical audits. Context-specific overlapping bits, such as `TX_DMAU` and `TX_MACE`, require code to know which EMAC status register it is interpreting.

## Test and Build Signals

Build signals include successful compilation of BF518-targeted EMAC, PTP, and RSI/SDH code with this header and the common BF51x headers, both with and without `_MISRA_RULES`. Shared BF516/BF518 code should show that BF518-only PTP register references are guarded or selected correctly.

Hardware-facing signals include correct EMAC operation at the `0xFFC03000` MMR range, successful PHY station-management reads/writes, expected RX/TX frame status and MMC counter behavior, working PTP timestamp snapshots/alarms/PPS generation through the `EMAC_PTP_*` registers, and functional RSI/SDH command, data, FIFO, status-clear, and exception paths at the `0xFFC03800` range.
