# Research: sources/valgrind/auxprogs/update-demangler

## Purpose
`update-demangler` assists manual updates of Valgrind's C++ demangler sources in `coregrind/m_demangle` from GCC's `libiberty` and `include` files.

## Important APIs/Data Structures
- `old_gcc_revision` is the GCC commit used in the previous import.
- `new_gcc_revision` is the target GCC commit for the new import.
- Work occurs under `/tmp/demangle`.
- The selected file set includes `ansidecl.h`, `demangle.h`, `dyn-string.h`, `safe-ctype.h`, `cp-demangle.*`, `cplus-dem.c`, `dyn-string.c`, `d-demangle.c`, `rust-demangle.c`, and `safe-ctype.c`.

## Control Flow
The script recreates `/tmp/demangle`, sparse-fetches GCC files for the old and new revisions, copies relevant files into revision directories, sparse-checks Valgrind `coregrind/m_demangle`, creates `new_m_demangle` by overlaying new GCC files, diffs old GCC files against Valgrind's old demangler to produce `our-changes`, and dry-runs that patch against the new import. It does not apply the patch automatically.

## Dependencies
It depends on POSIX shell, `git`, network access to GCC and Valgrind repositories, `cp`, `diff`, and `patch`. It assumes sparse checkout behavior and stable upstream file paths.

## Integration Points
The script supports coregrind demangler maintenance. Its outputs, especially `new_m_demangle` and `our-changes`, guide manual updates to Valgrind's source tree.

## Risks
- Revision constants must be edited by hand before use.
- It deletes and recreates `/tmp/demangle`.
- Network and upstream repository layout changes can break the process.
- Patch application is only dry-run; a maintainer must inspect conflicts and copy results deliberately.

## Test/Build Signals
Successful signals are populated old/new GCC directories, an `old_m_demangle` checkout, a `new_m_demangle` candidate, a generated `our-changes` patch, and a clean or understandable `patch --dry -p1` result.
