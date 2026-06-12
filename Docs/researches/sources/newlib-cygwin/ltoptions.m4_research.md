# Research: sources/newlib-cygwin/ltoptions.m4

## Purpose
`ltoptions.m4` is the Libtool option-handling layer used during Autoconf processing. It records options passed to Libtool entry macros, dispatches option-specific handlers, supplies defaults for omitted `LT_INIT` options, and preserves compatibility with older `AC_*` and `AM_*` Libtool macros.

## Important APIs/Data Structures
The central API is `LT_OPTION_DEFINE(MACRO-NAME, OPTION-NAME, CODE)`, which registers handler code for an option. `_LT_SET_OPTIONS` iterates a whitespace-normalized option list, while `_LT_SET_OPTION` records an individual option and invokes its registered handler if present. `_LT_IF_OPTION` and `_LT_UNLESS_OPTIONS` test whether option marker macros have been defined.

Options are stored as generated m4 macro names, produced by `_LT_MANGLE_OPTION`, and handlers are stored as generated names from `_LT_MANGLE_DEFUN`. The file defines `LT_INIT` handlers for `dlopen`, `win32-dll`, `shared`, `disable-shared`, `static`, `disable-static`, `fast-install`, `disable-fast-install`, `pic-only`, and `no-pic`. It also defines `LTDL_INIT` mode/type flags such as `nonrecursive`, `recursive`, `subproject`, `installable`, and `convenience`.

## Control Flow
Autoconf or aclocal loads the macro definitions, then user-facing macros such as `LT_INIT` or legacy wrappers call `_LT_SET_OPTIONS` or `_LT_SET_OPTION`. Each option is normalized into an internal marker macro, optionally dispatching registered handler code. For `LT_INIT`, `_LT_SET_OPTIONS` also applies defaults when neither side of a paired option was set: shared libraries, static libraries, PIC mode, and fast install are all initialized through their default handlers.

The option handlers mainly emit `AC_ARG_ENABLE` or `AC_ARG_WITH` probes and declare resulting shell variables through `_LT_DECL`. For example, shared/static/fast-install handlers parse yes/no or package-specific lists, while `win32-dll` conditionally probes assembler, `dlltool`, and `objdump` on Windows-like hosts.

## Dependencies
This file depends on Autoconf m4 primitives and Libtool support macros that are expected to be loaded elsewhere, especially `_LT_DECL`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AS_HELP_STRING`, `AC_CHECK_TOOL`, `AC_REQUIRE`, `AC_DIAGNOSE`, `AU_DEFUN`, and `AC_DEFUN`. Runtime configure output also relies on shell variables such as `PACKAGE`, `PATH_SEPARATOR`, and `host`.

## Integration Points
`ltoptions.m4` integrates with `LT_INIT` and `LTDL_INIT` callers in configure input and with generated `configure` scripts through the variables it declares: `enable_dlopen`, `enable_win32_dll`, `enable_shared`, `enable_static`, `enable_fast_install`, and `pic_mode`. The obsolete compatibility macros allow older build files using names such as `AC_ENABLE_SHARED`, `AC_DISABLE_STATIC`, `AC_LIBTOOL_DLOPEN`, and `AC_LIBTOOL_WIN32_DLL` to map into modern `LT_INIT` option state.

## Risks
Incorrect m4 quoting or mangling would make options silently collide or fail to dispatch. Unknown options currently produce only an m4 warning, so build maintainers may miss misspelled option names. The shared/static/fast-install package list parsing mutates `IFS`, so restoring it correctly is important. The Windows DLL handler assumes tool names can default to `as`, `dlltool`, and `objdump` if `AC_CHECK_TOOL` does not find prefixed tools.

## Test/Build Signals
Useful signals are successful `aclocal`/`autoconf` regeneration, absence of unknown-option warnings, and generated `configure --help` output containing the expected `--enable-shared`, `--enable-static`, `--enable-fast-install`, and `--with-pic` options. For Windows-like targets, configure logs should show `AS`, `DLLTOOL`, and `OBJDUMP` checks when `win32-dll` is selected.
