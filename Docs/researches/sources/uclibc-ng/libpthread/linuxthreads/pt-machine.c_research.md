# Research: sources/uclibc-ng/libpthread/linuxthreads/pt-machine.c

## Purpose
Forces emission of architecture-specific inline helpers from `<pt-machine.h>` by defining `PT_EI` empty before including the selected machine header.

## Important APIs/Data Structures
No direct functions are written here; the included machine header may emit external versions of helpers such as `testandset`, `__compare_and_swap`, or stack-frame accessors depending on architecture.

## Control Flow
Compile-time only: `#define PT_EI` changes the linkage/inline decoration used by the architecture header, then `<pt-machine.h>` is included.

## Dependencies
Depends entirely on the configured sysdeps `pt-machine.h` chosen by the build include path.

## Integration Points
Low-level spinlock code in `spinlock.h` and `spinlock.c` expects these machine primitives to be available either as inline helpers or external definitions.

## Risks
If an architecture header assumes `PT_EI` always has inline semantics, this translation unit may fail to emit required symbols or may emit duplicates. It is sensitive to build include ordering.

## Test/Build Signals
Build each architecture variant and check for unresolved or multiply defined `testandset`/CAS symbols. Lock stress tests indirectly validate that this file emitted the expected machine primitives.
