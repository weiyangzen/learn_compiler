# Research: sources/yasm/Mkfiles/dj/libyasm-stdint.h

## Purpose
This compatibility header supplies `uintptr_t` for the DJGPP non-configure build path.

## Important APIs/Data Structures
Its only public data type is `uintptr_t`, protected by `_UINTPTR_T_DEFINED`; it always typedefs `uintptr_t` as `unsigned long` when `_UINTPTR_T_DEFINED` is absent.

## Control Flow
The preprocessor checks whether `uintptr_t` has already been defined, supplies the missing definition, and prevents duplicate definitions with `_UINTPTR_T_DEFINED`.

## Dependencies
Depends on DJGPP compiler conventions and, on 64-bit Visual Studio variants, `<vadefs.h>`.

## Integration Points
Included as the platform-specific equivalent of generated `libyasm-stdint.h`, allowing libyasm headers to use fixed pointer-sized integer types.

## Risks
Wrong pointer-size assumptions would break ABI-sensitive code. The guard name must match compiler headers to avoid duplicate typedefs.

## Test/Build Signals
Successful compilation of the matching DJGPP project is the build signal.
