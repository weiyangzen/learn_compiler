# Research: sources/uclibc-ng/libc/misc/regex/Makefile.in

## Purpose
`Makefile.in` gates the regex implementation object behind uClibc regex support.

## Important APIs/Data Structures
- `CSRC-y := regex.c` names the expected regex source for this directory.
- `MISC_REGEX_*` variables derive source and object paths.
- `libc-$(UCLIBC_HAS_REGEX) += $(MISC_REGEX_OBJ)` conditionally links regex.
- `CLEAN_libc/misc/regex` removes generated objects.

## Control Flow
The file registers `libc/misc/regex`, maps `regex.c` to the output object, appends it to libc only when `UCLIBC_HAS_REGEX` is enabled, and adds a matching clean target.

## Dependencies
- Configuration symbol `UCLIBC_HAS_REGEX`.
- The local `regex.c` implementation referenced by `CSRC-y`.
- Top-level makerules for compiling the derived object list.

## Integration Points
- Controls whether POSIX regex symbols are part of libc.
- Allows small configurations to omit the regex engine entirely.

## Risks
- This work item includes the make rules but not `regex.c`; report conclusions for the implementation cannot be drawn from this file alone.
- If `UCLIBC_HAS_REGEX` is disabled, consumers requiring regex symbols will fail at link time.
- Source-list drift will break object generation or cleaning.

## Test/Build Signals
- Enabled regex builds should produce `libc/misc/regex/regex.o` and configured shared variants.
- Disabled regex builds should omit regex objects from libc.
- Verbose make output should reflect the conditional `libc-y` contribution.
