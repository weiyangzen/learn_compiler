# Research: sources/uclibc-ng/extra/scripts/create_makefiles.sh

## Purpose
This generator creates shallow per-directory `Makefile` files by copying depth-specific templates next to existing `Makefile.in` or `Makefile.arch` files.

## Important APIs/Data Structures
The script uses `USE_CMD to choose the copy command`, `RM="rm -f" for removal`, `and fixed glob patterns to choose templates such as Makefile.libs.lvl1`, `Makefile.objs.lvl3`, `and Makefile.arch.lvl4`.

## Control Flow
It first verifies it is run from the source root by checking `Makerules. It replaces the top-level Makefile`, `then walks glob classes in increasing depth. More specific passes intentionally overwrite earlier generic generated makefiles for utils`, `ldso`, `libpthread`, and libc architecture directories.

## Dependencies
It depends on POSIX shell, `rm`, `cp or USE_CMD`, `shell glob expansion`, `top-level Makerules`, `and the template files in extra/scripts`.

## Integration Points
Generated makefiles are part of uClibc's recursive make build system. The script is a bridge from maintained `Makefile.in`/`Makefile.arch` fragments to concrete recursive make entry points.

## Risks
Shell glob behavior for unmatched patterns can cause literal path processing on some shells. New directory layouts need explicit generator updates or they may get the wrong target template.

## Test/Build Signals
After running from the source root, expected directories should contain generated `Makefile` files with valid relative `top_srcdir` and `top_builddir`. A subsequent build validates coverage.
