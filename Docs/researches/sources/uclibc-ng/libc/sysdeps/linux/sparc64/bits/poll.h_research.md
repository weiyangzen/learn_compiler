# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/poll.h

## Purpose
Provides SPARC64 libc internal `<bits/poll.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `POLLIN=0x001`, `POLLPRI=0x002`, `POLLOUT=0x004`, `POLLRDNORM=0x040`, `POLLRDBAND=0x080`, `POLLWRNORM=POLLOUT`, `POLLWRBAND=0x100`, `POLLMSG=0x200`, `POLLREMOVE=0x400`, `POLLRDHUP=0x800`, `POLLERR=0x008`, `POLLHUP=0x010`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
