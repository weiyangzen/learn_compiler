# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/aarch64/libc-dl-tlsdesc.S

## Purpose
This assembly wrapper imports the `aarch64` dynamic-linker TLS descriptor implementation into the libc/NPTL architecture build. The file is intentionally a one-line include so the same descriptor assembly can be compiled with libc-specific flags.

## Important APIs/Data Structures
- Include target: `<ldso/ldso/aarch64/dl-tlsdesc.S>`.
- Provides the architecture TLS descriptor resolver symbols defined by the included assembly file.

## Control Flow
- There is no local control flow; assembly control flow is delegated to the included `dl-tlsdesc.S` implementation.
- Build flags such as `ASFLAGS-dl-tlsdesc.S = -DNOT_IN_libc=1` in the matching `Makefile.arch` alter how the included assembly is assembled.

## Dependencies
- Depends on the architecture `ldso/ldso/aarch64/dl-tlsdesc.S` path named in the include.
- Depends on generated TLS descriptor constants where the corresponding makefile emits `tlsdesc.h`.

## Integration Points
- Listed in `libc_arch_a_SSRC` by architectures that need libc archive TLS descriptor support.
- Coordinates with `dl-tls.h`, `tls.h`, and compiler-emitted TLSDESC relocations.

## Risks
- A missing or incompatible included assembly file breaks the architecture build.
- The wrapper has no local fallback, so build flags and generated descriptor headers must match the included implementation's assumptions.

## Test/Build Signals
- Build the architecture libc archive and confirm the TLS descriptor assembly assembles and links.
- TLS descriptor smoke tests should access `__thread` data through code paths that produce TLSDESC relocations.
