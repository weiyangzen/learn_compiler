# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/Makefile.inc

## Purpose
This build fragment declares the newlib machine-specific source files for the `microblaze` libc port.

## Important APIs/data structures
`libc_a_SOURCES` is the main build data structure. It is extended with assembly, C, and header files using Automake `%D%` path substitution. Conditional logic appears only where the fragment gates setjmp inclusion through a configure variable.

## Control flow
adds strlen.c, strcmp.c, strcpy.c, setjmp.S, and longjmp.S for MicroBlaze even though only this build fragment is in the work item. There is no runtime control flow; the fragment is evaluated by the build system to decide which sources become part of `libc.a` for this machine directory.

## Dependencies
It depends on the surrounding newlib Automake machinery, `%D%` expansion, and any configure conditionals referenced in the fragment. It does not include or inspect source files directly.

## Integration points
The integration point is the per-machine libc build. These lines decide whether the listed machine overrides shadow generic implementations, so missing or extra entries change exported libc behavior for the target.

## Risks
Risks are stale source lists, conditional mismatch with target configuration, and accidentally omitting helper headers from distribution sources. A one-line fragment is simple but can still break archive contents if the file names drift.

## Test/build signals
Build signals are generated Makefile contents containing the expected paths, successful `make all-target-newlib` for the architecture, and object/archive inspection showing the intended symbols in libc.a.
