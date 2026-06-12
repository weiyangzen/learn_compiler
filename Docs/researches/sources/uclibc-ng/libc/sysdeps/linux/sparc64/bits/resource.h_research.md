# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/resource.h

## Purpose
Provides SPARC64 libc internal `<bits/resource.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `RLIMIT_CPU=RLIMIT_CPU`, `RLIMIT_FSIZE=RLIMIT_FSIZE`, `RLIMIT_DATA=RLIMIT_DATA`, `RLIMIT_STACK=RLIMIT_STACK`, `RLIMIT_CORE=RLIMIT_CORE`, `RLIMIT_RSS=__RLIMIT_RSS`, `RLIMIT_NOFILE=RLIMIT_NOFILE`, `RLIMIT_OFILE=__RLIMIT_OFILE`, `RLIMIT_AS=RLIMIT_AS`, `RLIMIT_NPROC=__RLIMIT_NPROC`, `RLIMIT_MEMLOCK=__RLIMIT_MEMLOCK`, `RLIMIT_LOCKS=__RLIMIT_LOCKS. Data structures/types include __rlim_t`, `__rlim64_t`, `rlimit`, `rlimit64`, `timeval`, `rusage`, `__rlimit_resource`, `__rusage_who`, `__priority_which`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `bits/types.h`, `bits/time.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
