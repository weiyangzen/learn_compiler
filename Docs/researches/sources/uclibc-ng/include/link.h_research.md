# Research: sources/uclibc-ng/include/link.h

## Purpose
Defines the ELF dynamic-linker/debugger communication structures and `dl_iterate_phdr()` interface.

## Important APIs/Data Structures
Provides `ElfW(type) selection`, `struct r_debug`, `external _r_debug`, `_DYNAMIC[]`, `struct link_map`, `GNU struct dl_phdr_info`, `and dl_iterate_phdr() callback traversal API. TLS fields are conditionally present inside struct link_map` for libc builds.

## Control Flow
Preprocessor flow selects native ELF class, FDPIC/DSBT load address representations, shared-library `dlfcn.h` inclusion, and optional TLS metadata. Auditing interfaces are present only as disabled reference code.

## Dependencies
Includes `<features.h>`, `<elf.h>`, `<sys/types.h>`, `bits/elfclass.h`, and target-specific FDPIC/DSBT/TLS headers.

## Integration Points
Integrates with the runtime dynamic linker, debuggers using `DT_DEBUG`, and GNU consumers that inspect loaded program headers.

## Risks
`struct r_debug` and initial `struct link_map` fields are ABI protocols. Layout changes can break debuggers, loaders, and `dl_iterate_phdr()` consumers.

## Test/Build Signals
Shared-library builds should expose `_r_debug` and compile `dl_iterate_phdr()` clients. ABI checks should verify `ElfW` and FDPIC/DSBT layouts on relevant architectures.
