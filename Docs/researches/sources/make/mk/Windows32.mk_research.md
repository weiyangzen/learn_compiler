# Research: sources/make/mk/Windows32.mk

## Purpose
Supplies Windows-specific overrides for GNU Make's `Basic.mk` build path with MSVC and GCC toolchain variants.

## Important APIs/data structures
Defines `TARGET_TYPE`, `TOOLCHAIN`, `P2W`, Windows source groups, resource sources, tool-specific `CPPFLAGS`/`CFLAGS`/`LDFLAGS`/`LDLIBS`, output directories, object/exe suffixes, command templates, `PROG`, config header copy rule, and optional resource object rule.

## Control flow
Make variable indirection selects MSVC or GCC and release/debug settings.  It copies `src/config.h.W32`, builds optional UTF-8 resources when `rc`/`windres` is found, and runs Windows batch tests through `CHECK.cmd`.

## Dependencies
Depends on `Basic.mk`, Windows platform sources, either Visual Studio tools or GCC/windres, `cmd.exe`, Windows SDK libraries, and `src/config.h.W32`.

## Integration points
Provides a direct Windows build path outside POSIX configure/Automake and maps GNU Make source variables to native Windows tool invocations.

## Risks
`gcc_LDLIBS` references `w32_libs` while the defined list is `w32_LIBS`, which may be intentional environment override or a case typo.  Tool discovery and path conversion are sensitive to shell/CMD context.

## Test/build signals
Successful builds in `WinRel`, `WinDebug`, `GccRel`, or `GccDebug`, generation of `gnumake.exe`, optional resource compilation, and `tests/run_make_tests.bat` are validation signals.
