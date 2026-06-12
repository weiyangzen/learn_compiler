# Research: sources/newlib-cygwin/newlib/libc/machine/spu/machine/_types.h

## Purpose
Defines SPU machine-specific internal C type aliases used by newlib headers, especially width-sensitive scalar, pointer, and time-related types.

## Important APIs/Data Structures
Type aliases include `_fpos64_t`, `__dev_t`, `__uid_t`, `__gid_t`. Guard and configuration macros include `_MACHINE__TYPES_H`, `__machine_fpos_t_defined`, `__machine_fpos64_t_defined`, `__machine_dev_t_defined`, `__machine_uid_t_defined`, `__machine_gid_t_defined`.

## Control Flow
There is no runtime flow. The preprocessor guard selects the SPU type definitions at header inclusion time.

## Dependencies
Depends on the SPU ABI's integer, pointer, and long sizes and the newlib `_types.h` layering model.

## Integration Points
Integrated through newlib's machine include path so public headers derive their base typedefs from this machine file.

## Risks
Risks are ABI breakage from changing a typedef width or signedness, which would affect structs, syscalls, and binary compatibility.

## Test/Build Signals
Build signals are successful compilation of libc and user headers. ABI signals are sizeof/alignment checks for exposed newlib types on SPU.
