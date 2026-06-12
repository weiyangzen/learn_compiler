# Research: sources/valgrind/Makefile.tool-tests.am

## Purpose
`Makefile.tool-tests.am` is a shared Automake fragment for Valgrind tool test directories and `perf/Makefile.am`. It supplies include paths, platform macros, test compiler flags, Darwin dSYM handling, and clean/check hooks common to test programs.

## Important APIs/Data Structures
- `AM_CPPFLAGS` adds top source/build include directories, coregrind, VEX public headers, and configured `VGA_`, `VGO_`, `VGP_`, and `VGPV_` platform defines.
- Secondary platform builds add `VGA_SEC_...` and `VGP_SEC_...` defines.
- `AM_CFLAGS` and `AM_CXXFLAGS` provide warning and debug defaults plus `@FLAG_FNO_STACK_PROTECTOR@`.
- `AM_CCASFLAGS = $(AM_CPPFLAGS)` makes assembler preprocessing see the same platform macros.
- Darwin builds set `noinst_DSYMS = $(check_PROGRAMS)`.

## Control Flow
Automake conditionals append flags for secondary platforms, ABI macros, Solaris, Darwin, and Clang-specific warning suppressions. `check-local` depends on `build-noinst_DSYMS`, and `clean-local` depends on `clean-noinst_DSYMS`, both provided by `Makefile.all.am`.

## Dependencies
It includes `$(top_srcdir)/Makefile.all.am`, so it depends on shared dSYM targets and configured platform variables. It also depends on include directories for Valgrind coregrind and VEX public headers, and on compiler feature checks substituted by configure.

## Integration Points
Tool-specific test makefiles include this fragment to avoid repeating platform setup. Test source files can rely on Valgrind platform macros and headers without manually adding include paths.

## Risks
- The secondary platform macro `VGP_SEC_@VGCONF_ARCH_PRI@_@VGCONF_OS@` appears to combine `SEC` with the primary arch token; any change should verify intended downstream usage.
- Clang warning suppressions are tied to known noisy test files; removing them may turn historical tests into warning-heavy builds.
- Solaris flags deliberately enforce threaded errno and remove large-file defaults because some tests control large-file behavior themselves.

## Test/Build Signals
Signals are successful `make check` in individual tool test directories, Darwin `.dSYM` generation for `check_PROGRAMS`, and clean removal of generated dSYMs. Compiler-warning regressions are a direct signal because this fragment controls common test warning policy.
