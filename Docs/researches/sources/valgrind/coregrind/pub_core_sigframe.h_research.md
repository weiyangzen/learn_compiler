# Research: sources/valgrind/coregrind/pub_core_sigframe.h

## Purpose
Declares construction and destruction of client signal delivery frames.

## Important APIs/Data Structures
Defines `VKI_SEGV_MADE_UP_GPF`. Exports `VG_(sigframe_create)`, platform-specific `VG_(sigframe_destroy)`, and Solaris `VG_(sigframe_return)`.

## Control Flow
Signal delivery builds a frame on the client stack or altstack with saved CPU state and mask. Signal return removes the frame and restores guest state.

## Dependencies
Includes `pub_core_basics.h` and `pub_core_vki.h`.

## Integration Points
Used by signal handling, thread state restoration, syscall interruption, alternate signal stacks, and platform-specific signal ABI code.

## Risks
Frame layouts are platform ABI-sensitive. Wrong `isRT` handling or ucontext conversion can corrupt client registers or stack. The made-up SEGV code is internal-only.

## Test/Build Signals
Signal tests should cover handler delivery, altstack, real-time versus old frames where applicable, nested signals, signal return, and Solaris context return.
