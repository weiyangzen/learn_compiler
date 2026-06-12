# Research: sources/uclibc-ng/utils/porting.h

## Purpose
`porting.h` is a portability umbrella for uClibc-ng utility programs. It centralizes system headers, feature headers, mmap differences, target word-size overrides, endian detection, and small compatibility macros so utility code can compile across hosts while sometimes reasoning about a target ABI.

## Important APIs/Data Structures
- `ARRAY_SIZE(arr)` provides a local array length macro when one is not already defined.
- `PATH_MAX` is supplied from `_POSIX_PATH_MAX` for systems that do not define it, with SunOS called out.
- `UCLIBC_RUNTIME_PREFIX` defaults to `/` if the build did not supply a runtime prefix.
- `UCLIBC_ENDIAN_LITTLE`, `UCLIBC_ENDIAN_BIG`, `and UCLIBC_ENDIAN_HOST` normalize host byte order for users such as ELF readers.
- `attribute_noreturn` abstracts GCC/ICC `__attribute__((__noreturn__))`.
- `ARCH_NATIVE_BIT` can override `__WORDSIZE` before code uses `ElfW()` to model the target word size rather than the compiler host.

## Control Flow
This header has no runtime control flow. Its compile-time flow is conditional inclusion and macro selection: include generated `config.h` when available, select Windows mmap compatibility vs POSIX `sys/mman.h`, include extra linker/ELF support under `BUILDING_LINKAGE`, override `__WORDSIZE` under `ARCH_NATIVE_BIT`, compute host endian macros from platform byte-order symbols, and stop compilation if byte order cannot be inferred.

## Dependencies
It depends on standard C/POSIX headers, `sys/param.h`, `sys/stat.h`, `sys/types.h`, `and sys/mman.h on non-Windows hosts. Windows builds include mmap-windows.c directly. Linkage builds additionally depend on link.h`, `bswap.h`, `and dl-defs.h; dmalloc builds include dmalloc.h`.

## Integration Points
The header is meant to be included by uClibc-ng utility sources that need consistent host/target ELF and filesystem behavior. The `ElfW()` word-size override is especially important for host utilities such as `readelf.host` that inspect target-format ELF objects.

## Risks
- Overriding `__WORDSIZE` after system headers have used it can be fragile; this file includes `link.h` immediately before the override to support `ElfW()`, but consumers must avoid conflicting assumptions.
- Including a `.c` file for Windows mmap compatibility can create duplicate-symbol or ordering problems if multiple translation units include it in the same link.
- Endian detection depends on platform macros; unsupported hosts fail at preprocessing with `Unknown host byte order!`.

## Test/Build Signals
Successful compilation of the uClibc-ng utility programs is the primary signal. Cross-target utilities should be checked for correct `Elf32`/`Elf64` selection via `ARCH_NATIVE_BIT`, and endian-sensitive readers should be exercised on both same-endian and swapped-endian ELF inputs.
