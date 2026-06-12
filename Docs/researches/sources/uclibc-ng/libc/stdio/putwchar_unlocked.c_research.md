# Research: sources/uclibc-ng/libc/stdio/putwchar_unlocked.c

## Purpose

This file builds the unlocked variant for the `putwchar.c` stdio implementation by defining `__DO_UNLOCKED` and including the shared source body.

## Important APIs/Data Structures

The key API is the generated unlocked stdio entry point for `putwchar_unlocked`. Local state is limited to the `__DO_UNLOCKED` macro and include `putwchar.c`; stream data comes from the included implementation.

## Control Flow

The compiler enters the included file with the unlocked branch enabled. At runtime the resulting function uses the shared buffer/orientation/error logic but omits the outer public stream lock that the locked wrapper adds in threaded builds.

## Dependencies

Depends directly on `putwchar.c and indirectly on _stdio.h`, `FILE`, buffer macros, errno helpers, hidden-symbol annotations, and uClibc feature macros selected by the included file.

## Integration Points

Integrates with libc object selection so locked and unlocked stdio APIs share one implementation source while emitting distinct symbols when the configuration requires them.

## Risks

Macro-controlled inclusion is sensitive to ordering: moving the define or changing the included file can silently produce the locked branch, lose aliases, or duplicate symbols.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.
