# Research: sources/newlib-cygwin/newlib/libc/stdio64/Makefile.inc

## Purpose
`stdio64/Makefile.inc` wires the large-file stdio64 implementation into newlib's build and documentation generation.

## Important APIs/Data Structures
The important build variables are `libc_a_SOURCES`, `libc_a_CPPFLAGS_%C%`, `LIBC_CHEWOUT_FILES`, and `LIBC_CHAPTERS`. The guarded source list includes `fdopen64.c`, `fgetpos64.c`, `fopen64.c`, `freopen64.c`, `fseeko64.c`, `fsetpos64.c`, `ftello64.c`, `stdio64.c`, and `tmpfile64.c`.

## Control Flow
When `HAVE_STDIO64_DIR` is true, the file conditionally adds all stdio64 sources unless building EL/IX level 1. It then adds an include path back to the normal stdio directory. Documentation chewout files and the `stdio64.tex` chapter are listed outside the EL/IX source guard.

## Dependencies
It depends on automake conditionals `HAVE_STDIO64_DIR` and `ELIX_LEVEL_1`, the `%D%` and `%C%` make fragments, and the neighboring `../stdio` headers needed by the source files.

## Integration Points
This make fragment is the build-system integration point for the `__LARGE64_FILES` stdio wrappers. It also hooks function documentation into newlib's manual-generation pipeline.

## Risks
A mismatch between source inclusion and header/API exposure can create missing large-file symbols. EL/IX level gating can intentionally omit implementations, and the include path must remain aligned with stdio internals such as `local.h`.

## Test/Build Signals
Build signals are the stdio64 objects appearing in `libc.a` when the directory and EL/IX conditions permit, plus generated `.def` documentation and `stdio64.tex` chapter inclusion.
