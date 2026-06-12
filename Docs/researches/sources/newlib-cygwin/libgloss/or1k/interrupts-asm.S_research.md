# Research: sources/newlib-cygwin/libgloss/or1k/interrupts-asm.S

## Purpose
Implements low-level OR1K external interrupt dispatch and PIC line mask helpers.

## Important APIs/Data Structures
Exports `_or1k_interrupt_handler`, `or1k_interrupt_enable`, and `or1k_interrupt_disable`. Uses `_or1k_interrupt_handler_table`, `_or1k_interrupt_handler_data_ptr_table`, PICSR, and PICMR SPRs.

## Control Flow
The dispatcher saves the link register, reads pending bits from PICSR, finds the first set bit, looks up handler and data pointer tables, calls registered handlers, clears each handled bit locally, then writes the remaining status back to PICSR. Enable/disable helpers set or clear a bit in PICMR for the requested IRQ line.

## Dependencies
Depends on `or1k-asm.h`, `or1k-sprs.h`, and tables initialized by `interrupts.c`/`util.c`.

## Integration Points
Installed as the external interrupt exception handler by `_or1k_init`; line handlers are registered through `or1k_interrupt_handler_add` and used by UART support.

## Risks
No handler case silently clears the pending bit. The disable mask uses a 16-bit immediate pattern, so IRQ lines above that range require scrutiny.

## Test/Build Signals
Runtime tests should register multiple IRQ handlers, trigger multiple pending lines, verify data pointer delivery, and confirm PICMR masks change as expected.
