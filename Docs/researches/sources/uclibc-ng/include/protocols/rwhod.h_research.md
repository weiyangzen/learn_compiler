# Research: sources/uclibc-ng/include/protocols/rwhod.h

## Purpose

`rwhod.h` declares the wire structures and constants for the legacy rwho status broadcast protocol.

## Important APIs and Data Structures

The file defines `struct outmp` for per-user terminal sessions and `struct whod` for host status, boot time, load averages, send time, and an array of `outmp` records. Constants include `WHODVERSION` and `WHODTYPE_STATUS`.

## Control Flow

No functions are present. Daemons serialize or parse the structures and use version/type fields to identify status messages.

## Dependencies

It depends on `<sys/types.h>` for integer/time types and includes `<paths.h>` for path constants such as the rwho spool directory.

## Integration Points

Integration points are `rwhod` implementations, rwho clients, and compatibility builds of old BSD network utilities.

## Risks

The protocol is legacy and structure layout is wire-visible, so padding, byte order, and time/load field width differences are the main portability risks.

## Test and Build Signals

Signals include compiling rwhod consumers, verifying serialized structure layout against expected protocol packets, and checking `_PATH_RWHODIR` use on the target rootfs.
