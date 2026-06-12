# Research: sources/uclibc-ng/include/net/if_shaper.h

## Purpose
Declares legacy Linux traffic shaper configuration constants and request structure.

## Important APIs/Data Structures
Exports shaper queue/latency/burst constants, commands `SHAPER_SET_DEV`, `SHAPER_SET_SPEED`, `SHAPER_GET_DEV`, `SHAPER_GET_SPEED`, `and struct shaperconf` with command plus unioned device name or speed fields.

## Control Flow
No runtime flow. The header emits constants and a small ioctl payload structure inside C linkage wrappers.

## Dependencies
Includes `<features.h>`, `<sys/types.h>`, `<net/if.h>`, `and <sys/ioctl.h>`.

## Integration Points
Used by old shaper device configuration tools and depends on kernel ioctl conventions.

## Risks
Constants use `HZ` without defining it locally, so consumers need an environment where `HZ` is visible. The 14-byte device name is narrower than modern interface name size.

## Test/Build Signals
Compile tests should ensure `struct shaperconf` and command macros are available when including prerequisite kernel/user headers.
