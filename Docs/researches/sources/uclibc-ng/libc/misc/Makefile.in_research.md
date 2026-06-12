# Research: sources/uclibc-ng/libc/misc/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/Makefile.in` is the object manifest for the uClibc-ng misc libc umbrella area. It records which source files become libc objects, which feature symbols gate optional code, and how clean targets remove generated objects.

## Important APIs/Data Structures

- Includes subcomponent manifests for assert, auxv, ctype, dirent, error, elf, file, fnmatch, ftw, fts, getloadavg, glob, internals, locale, mntent, pthread, regex, search, statfs, syslog, sysvipc, time, ttyent, utmp, uchar, wchar, wctype, and wordexp.
- It has no object list of its own; all object variables are populated by included fragments.

## Control Flow

During make parsing, this fragment appends its subdirectory to `subdirs`, derives source and output paths from `top_srcdir` and `top_builddir`, builds an object list with `patsubst` or explicit names, appends those objects to the relevant libc aggregate, and registers a directory-specific clean rule.

## Dependencies

It depends on make variables supplied by `Rules.mak` and configuration symbols such as `UCLIBC_HAS_*`, plus the source files named in the fragment.

## Integration Points

It integrates every misc libc subdirectory into one umbrella include point, allowing the parent `Makefile` to pull the full misc object graph into the libc build.

## Risks

The main risks are feature-gate drift, stale object lists, and cleanup patterns that do not match every generated suffix. Wildcard-based manifests can also pick up new C files unintentionally, while explicit manifests can forget new files.

## Test/Build Signals

Build signals are the expansion of the `libc-y`, `libc-static-y`, `libc-shared-y`, `or feature-specific aggregate variables and successful execution of the matching CLEAN_*` target.
