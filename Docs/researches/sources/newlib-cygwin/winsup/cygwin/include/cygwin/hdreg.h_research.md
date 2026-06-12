# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/hdreg.h

## Purpose
Defines a Linux-compatible `HDIO_GETGEO` ioctl and `hd_geometry` layout for disk geometry queries.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `hd_geometry`; typedefs none declared; and macros/constants `HDIO_GETGEO`. The header role is Cygwin-private public ABI include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_HDREG_H_` guard; conditional blocks gate declarations on `_CYGWIN_HDREG_H_`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates with filesystem, device, and descriptor-facing libc entry points where user code needs stable constants or structure layouts for syscalls and ioctls.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; ioctl and flag values are externally visible kernel/runtime contracts.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
