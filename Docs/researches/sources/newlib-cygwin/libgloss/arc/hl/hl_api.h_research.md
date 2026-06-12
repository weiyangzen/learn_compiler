# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_api.h

## Purpose

`hl_api.h` declares the ARC high-level hostlink protocol API and syscall number namespace.

## Important APIs and Data Structures

Important definitions are `HL_SYSCALL_OPEN` through `HL_SYSCALL_USER`, `HL_GNUIO_EXT_VENDOR_ID`, `HL_GNUIO_EXT_FSTAT`, packing/unpacking prototypes, `_hl_message`, `_user_hostlink`, `_hl_iochunk_size`, and `_hl_delete`.

## Control Flow

Consumers include the header, use syscall IDs with `_hl_message` format strings, or use GNU IO extension IDs with `_user_hostlink`.

## Dependencies

It depends on `<stdint.h>` and `hl_toolchain.h` for `__uncached` annotations used in pointer types.

## Integration Points

This header is the shared contract between hostlink syscall wrapper files and the message implementation in `hl_api.c`/`hl_gw.c`.

## Risks

Changing syscall numbers or vendor extension IDs breaks host debugger compatibility. Prototype changes must remain synchronized with all wrapper files.

## Test and Build Signals

Build signals are consistent compilation of all hostlink wrappers. Runtime signals are host tools recognizing the syscall and extension IDs.
