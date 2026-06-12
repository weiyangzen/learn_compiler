# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/mips/regdef.h

## Purpose
This MIPS header centralizes register-name definitions for assembly sources by including the system integer and floating-point register definition headers. It prevents duplicate inclusion with `_REGDEF_H`.

## Important APIs/Data Structures
- Includes `<sys/regdef.h>` and `<sys/fpregdef.h>`.
- Defines `_REGDEF_H` as the include guard.
- Provides symbolic register names consumed by MIPS assembly files in this sysdeps area.

## Control Flow
- Header-only; there is no runtime control flow.
- Assembly preprocessing expands register aliases before assembling spin-lock or TLS-related MIPS sources.

## Dependencies
- Depends on system MIPS register definition headers being available and matching the selected ABI.
- Used by assembly that expects conventional register aliases.

## Integration Points
- Supports MIPS NPTL assembly sources such as spin-lock implementations listed in this group.
- Keeps MIPS register naming consistent across included assembly files.

## Risks
- Wrong ABI register definitions can assemble successfully but use incorrect calling-convention registers.
- Include-guard conflicts with system headers need to remain compatible.

## Test/Build Signals
- Build MIPS assembly sources that include this header under each supported ABI.
- Assembly listings should show expected register aliases after preprocessing.
