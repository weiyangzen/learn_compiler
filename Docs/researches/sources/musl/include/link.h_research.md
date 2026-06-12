# Research: sources/musl/include/link.h

## Purpose
Declares dynamic-loader inspection structures and `dl_iterate_phdr` using the native ELF word size. The file has 53 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `dl_phdr_info`, `link_map`, `r_debug`. Function declarations include `dl_iterate_phdr`. Function-like macros include `ElfW`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `elf.h`, `bits/alltypes.h`, `bits/link.h`. `bits/alltypes.h` type requests: `size_t`, `uint32_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Bridges `elf.h`, `bits/link.h`, and the dynamic loader ABI exposed to debuggers and `dl_iterate_phdr` consumers.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/link.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
