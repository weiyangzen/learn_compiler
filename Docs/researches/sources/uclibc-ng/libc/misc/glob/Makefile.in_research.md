# Research: sources/uclibc-ng/libc/misc/glob/Makefile.in

## Purpose
`Makefile.in` selects either GNU-style glob or the SUSv3 glob implementation and includes the matching 64-bit variant.

## Important APIs/Data Structures
- `VARIANT := $(if $(UCLIBC_HAS_GNU_GLOB),,-susv3)` chooses the filename suffix.
- `CSRC-y := glob$(VARIANT).c` and `CSRC-y += glob64$(VARIANT).c` pair 32-bit and 64-bit sources.
- `libc-$(UCLIBC_HAS_GLOB) += $(MISC_GLOB_OBJ)` gates all glob symbols.
- `MISC_GLOB_*` variables derive object paths.
- `CLEAN_libc/misc/glob` removes generated objects.

## Control Flow
The file computes a source-name variant from `UCLIBC_HAS_GNU_GLOB`, builds both normal and 64-bit object names from that choice, and links them only when `UCLIBC_HAS_GLOB` is enabled.

## Dependencies
- uClibc configuration symbols `UCLIBC_HAS_GLOB` and `UCLIBC_HAS_GNU_GLOB`.
- The listed GNU sources `glob.c` and `glob64.c`.
- The listed SUSv3 sources `glob-susv3.c` and `glob64-susv3.c`.

## Integration Points
- Controls which semantic implementation backs public `glob`, `globfree`, `glob64`, `and globfree64`.
- Ensures the 64-bit wrapper tracks the same selected variant as the base object.

## Risks
- A wrong `VARIANT` expression can mix GNU and SUSv3 semantics or build a nonexistent filename.
- Downstream code may observe behavior differences for GNU extensions, sorting, escaping, and directory callbacks.
- Both variant source pairs must stay buildable because configuration selects between them.

## Test/Build Signals
- With `UCLIBC_HAS_GNU_GLOB=y`, build output should include `glob.o` and `glob64.o`.
- Without GNU glob but with `UCLIBC_HAS_GLOB=y`, output should include `glob-susv3.o` and `glob64-susv3.o`.
- With `UCLIBC_HAS_GLOB` disabled, no glob objects should be added to libc.
