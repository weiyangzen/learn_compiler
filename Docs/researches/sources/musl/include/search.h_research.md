# Research: sources/musl/include/search.h

## Purpose
Declares POSIX/GNU table, tree, hash, queue, and linked-list search APIs. The file has 63 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `ACTION`, `VISIT`, `ENTRY`. Public records/enums include `entry`, `hsearch_data`, `qelem`. Function declarations include `hcreate`, `hdestroy`, `hsearch`, `hcreate_r`, `hdestroy_r`, `hsearch_r`, `insque`, `remque`, `int`, `tdelete`, `tfind`, `tsearch`, `twalk`, `tdestroy`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `size_t`. Conditional surfaces depend on `_GNU_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/search.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
