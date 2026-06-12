# Research: sources/newlib-cygwin/libgloss/cr16/intable.c

## Purpose

`intable.c` defines the default CR16 CompactRISC dispatch table. It maps selected trap vector slots to default handlers and leaves other slots empty.

## Important APIs and Data Structures

- Exports `void (* const _dispatch_table[32])(void)`.
- Uses handler symbols `svc_handler`, `dvz_handler`, `flg_handler`, `und_handler`, and `iad_handler`.
- Includes `<stdio.h>` for `NULL` and `<sys/libh.h>` for handler declarations.

## Control Flow

The file is data-only at runtime. After `crt1.S` enables the extended dispatch bit in the `cfg` register, the processor or runtime trap mechanism can index `_dispatch_table`. Populated slots route SVC, divide-by-zero, flag, undefined-instruction, and illegal-address traps to their handlers; null slots have no default handler.

## Dependencies

The table depends on the CR16 dispatch layout matching the selected indices and on the handler functions being linked from `libh.a`. It also depends on `sys/libh.h` declaring the handler names consistently.

## Integration Points

`Makefile.inc` includes this file and the handler implementations in `libh.a`. `crt1.S` configures dispatch table width, making this table part of the startup/trap handling contract.

## Risks

The array is declared with 32 entries but initializes only the first 16 explicitly; C zero-initializes the rest, which is intentional but easy to misread. A wrong index silently routes traps incorrectly. Null entries can lead to unhandled exceptions if the runtime does not provide a fallback.

## Test and Build Signals

Signals include successful linkage of all referenced handlers, a symbol table containing `_dispatch_table`, and trap tests demonstrating each populated vector reaches the matching host-service handler.
