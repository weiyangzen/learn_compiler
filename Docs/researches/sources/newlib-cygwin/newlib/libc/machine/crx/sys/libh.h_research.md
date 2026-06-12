# Research: sources/newlib-cygwin/newlib/libc/machine/crx/sys/libh.h

## Purpose
Declares CRX default dispatch table and exception handler prototypes.

## Important APIs/Data Structures
Declares `_dispatch_table` and handler prototypes for `svc_handler`, `dvz_handler`, `flg_handler`, `und_handler`, and `iad_handler`.

## Control Flow
No runtime flow in the header; comments document the first CompactRISC dispatch-table slots.

## Dependencies
Depends on CRX startup/trap code defining the table and handlers.

## Integration Points
Integrated with CRX trap startup and service handling code.

## Risks
Risk is declaration or dispatch-table ordering drift from the architecture/runtime definition.

## Test/Build Signals
Header compile plus runtime link of CRX trap support should resolve all declarations.
