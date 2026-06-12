# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/elfclass.h

## Purpose
Defines common Linux/uClibc ELF class selection for use behind the corresponding public header. In this subset it supplies target ELF class macro selection.

## Important APIs/Data Structures
Important extracted symbols include `uint32_t`, `__ELF_NATIVE_CLASS`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_LINK_H`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<bits/wordsize.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

