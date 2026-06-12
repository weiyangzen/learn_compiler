# Research: sources/valgrind/coregrind/pub_core_syscall.h

## Purpose
Declares low-level syscall execution helpers and canonical `SysRes` constructors for supported platforms.

## Important APIs/Data Structures
Defines PPC64 `SC_FLAG`/`SCV_FLAG`, `VG_(do_syscall)` with eight `RegWord` arguments, convenience `vgPlain_do_syscall0..8` macros, platform-specific `VG_(mk_SysRes_*)`, generic success/error constructors, and `VG_(strerror)`.

## Control Flow
Core wrappers invoke `VG_(do_syscall)` through arity macros. Raw platform return registers are converted into canonical `SysRes` values by architecture-specific constructors.

## Dependencies
Includes `pub_core_basics.h`.

## Integration Points
Used by libc wrappers, address-space manager, syswrap, signal helpers, file/process operations, and any core path that must enter the kernel directly.

## Risks
Argument widening matters on 64-bit platforms. PPC64 syscall instruction flags must stay synchronized with VEX and assembly. Platform return conventions differ significantly.

## Test/Build Signals
Syscall tests should cover all arities used by wrappers, error/success conversion, multi-result platforms, PPC64 sc/scv selection, and `strerror` mappings.
