# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/bits/fcntl.h

## Purpose
Publishes an architecture-specific ABI header with constants, layouts, or helper macros required by public libc headers and low-level implementation files. This file is a powerpc abi header component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`, `O_CLOEXEC`, `O_DIRECT`, `plus 66 more. Direct includes: sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h. Named structs/unions/enums: flock`, `flock64`, `iovec`.

## Control Flow
There is no standalone runtime path. Preprocessor guards expose constants and structures conditionally based on feature macros, word size, kernel compatibility, and libc configuration.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Included by higher-level libc public headers and internal wrappers; constants must remain compatible with Linux UAPI and uClibc-ng generic code.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
