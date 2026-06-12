# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/fcntl.h

## Purpose
Provides SPARC64 libc internal `<bits/fcntl.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `O_RDONLY=0x0000`, `O_WRONLY=0x0001`, `O_RDWR=0x0002`, `O_ACCMODE=0x0003`, `O_APPEND=0x0008`, `O_ASYNC=0x0040`, `O_CREAT=0x0200`, `O_TRUNC=0x0400`, `O_EXCL=0x0800`, `O_SYNC=0x2000`, `O_NONBLOCK=0x4000`, `O_NDELAY=(0x0004 | O_NONBLOCK). Data structures/types include flock`, `flock64`, `iovec`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
