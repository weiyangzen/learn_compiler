# Research: sources/newlib-cygwin/lt~obsolete.m4

## Purpose
`lt~obsolete.m4` is a Libtool aclocal compatibility shim. It provides no-op `AC_DEFUN` definitions for macro names that older Libtool releases exposed, preventing aclocal from pulling in an incompatible system `libtool.m4` while bootstrapping with local Libtool macros.

## Important APIs/Data Structures
The file defines `LTOBSOLETE_VERSION` for aclocal discovery and then conditionally defines many obsolete macro names with `m4_ifndef([NAME], [AC_DEFUN([NAME])])`. The names cover older Libtool configuration hooks such as `AC_LIBTOOL_LINKER_OPTION`, `_LT_AC_SYS_LIBPATH_AIX`, `AC_LIBTOOL_SYS_OLD_ARCHIVE`, `AC_LIBTOOL_PROG_CC_C_O`, `AC_LIBTOOL_PROG_LD_SHLIBS`, language configuration macros, and related `_LT_*` helpers.

There are no shell data structures. The data is the compatibility name set itself.

## Control Flow
When aclocal scans the m4 files, this file appears late because of its filename and supplies visible `AC_DEFUN` entries for obsolete macro names. During m4 expansion, each definition is guarded by `m4_ifndef`, so an already-defined real macro is left intact. Missing obsolete names become empty macros, satisfying aclocal without changing generated configure behavior materially.

## Dependencies
The file depends on m4 `m4_ifndef` and Autoconf `AC_DEFUN`. It is designed to coexist with the rest of the Libtool macro set and with aclocal's macro discovery behavior.

## Integration Points
Its main integration point is the bootstrap/autoreconf pipeline, especially aclocal scanning. It protects local Libtool imports from accidental mixing with system-wide older Libtool macro files when build inputs still mention withdrawn macro names.

## Risks
The compatibility list must remain complete for withdrawn names still referenced by local macros or user configure inputs. Adding a no-op for a macro that should have real behavior could hide a missing dependency, though the guarded form reduces the chance of overriding a valid definition. The filename is intentional for ordering; renaming it could break the late-inclusion behavior.

## Test/Build Signals
Successful `aclocal` or `autoreconf` without pulling an older system `libtool.m4` is the key signal. Generated configure output should not depend on these no-op bodies for active behavior; if removing this file changes aclocal inclusion order or produces obsolete macro errors, it is still serving its compatibility role.
