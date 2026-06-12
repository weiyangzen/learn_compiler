# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF526.h

## Purpose

`cdefBF526.h` is the ADSP-BF526 register pointer header. It combines the shared BF52x pointer map with BF526-only Ethernet MAC and USB pointer definitions so low-level software can access those peripherals by symbolic `p...` names.

## Important APIs/Data Structures

The file exposes macro-defined volatile pointers. It includes `defBF526.h`, `cdef_LPBlackfin.h`, and `cdefBF52x_base.h`.

The BF526-specific EMAC surface includes operation mode, MAC address, hash filter, station management, flow control, VLAN, wake-up frame filters, system status/control, RX/TX status and sticky/IRQ-enable registers, MMC interrupt controls, and RX/TX statistic counters. The USB surface matches the BF52x USB block shape: control/status, packet control, FIFOs, OTG, PHY, non-indexed endpoint control for endpoints 0-7, and channel configuration registers.

## Control Flow

There is no runtime behavior. The preprocessor include sequence establishes address definitions and common pointer macros first, then appends BF526 EMAC and USB pointer aliases. Optional MISRA pragmas surround the macro definitions.

## Dependencies

All EMAC and USB address macros must be defined by `defBF526.h` or headers it includes. Common BF52x symbols are supplied by `cdefBF52x_base.h`. The file assumes the low-power Blackfin core definitions from `cdef_LPBlackfin.h`.

## Integration Points

Network, USB, board bring-up, boot, and diagnostic code for BF526 can include this file to get both common BF52x register pointers and the BF526-specific communication peripherals. The EMAC macro names match the BF527 and BF537 style closely, which supports shared driver code gated by chip headers.

## Risks

The EMAC and USB macros are raw 32-bit and 16-bit volatile pointer casts; mismatched access width or wrong chip selection will compile but can produce invalid hardware transactions. The Ethernet statistic counter names are numerous and easy to confuse. The file duplicates large USB and EMAC blocks that also appear in related chip headers, so maintenance changes must stay synchronized.

## Test/Build Signals

Preprocessor tests should include `cdefBF526.h` and reference representative `pEMAC_*`, `pUSB_*`, and inherited `pDMA*` or `pUART*` macros. A useful compile signal is that both 32-bit EMAC counters and 16-bit USB controls type-check in driver code. MISRA builds should also confirm the diagnostic push/pop pragmas remain balanced.
