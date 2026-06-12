# Research: sources/newlib-cygwin/newlib/acinclude.m4

## Purpose

`acinclude.m4` provides Newlib-specific Autoconf macros that are shared by the configure scripts under `sources/newlib-cygwin/newlib`. It centralizes the project version definitions and the `NEWLIB_CONFIGURE` macro used by subdirectory `configure.in` files to initialize Automake, canonicalize the target host, process Newlib feature options, load target policy from `configure.host`, and export Makefile substitution variables.

The file is hand-maintained project configury rather than generated Autotools output. Its main job is to make every Newlib subconfigure interpret the same option set and produce consistent Automake conditionals for target-specific library builds.

## Important APIs and Data Structures

- `DEF_NEWLIB_MAJOR_VERSION`, `DEF_NEWLIB_MINOR_VERSION`, and `DEF_NEWLIB_PATCHLEVEL_VERSION` are `AC_DEFUN` wrappers around `m4_define` values for the Newlib version components.
- `DEF_NEWLIB_VERSION` composes `NEWLIB_VERSION` from the component macros. `NEWLIB_CONFIGURE` requires this macro before it performs the main setup.
- `NEWLIB_CONFIGURE(relative_top_newlib_dir)` is the primary macro. Its single argument is the relative path from the current configure directory to the top Newlib directory.
- Configure options parsed by the macro include `--enable-target-optspace`, `--enable-malloc-debugging`, `--enable-newlib-multithread`, `--enable-newlib-iconv`, `--enable-newlib-elix-level`, `--disable-newlib-io-float`, `--disable-newlib-supplied-syscalls`, and `--disable-newlib-fno-builtin`.
- Shell variables such as `target_optspace`, `malloc_debugging`, `newlib_multithread`, `newlib_iconv`, `newlib_elix_level`, `newlib_io_float`, `newlib_may_supply_syscalls`, and `newlib_fno_builtin` are the effective configuration state consumed by later target setup.
- Substituted Makefile variables include `newlib_basedir`, `abs_newlib_basedir`, `NEWLIB_CFLAGS`, `NO_INCLUDE_LIST`, `OBJEXT`, `lpfx`, `libm_machine_dir`, `machine_dir`, `shared_machine_dir`, and `sys_dir`.
- Automake conditionals exported from this macro include `MAY_SUPPLY_SYSCALLS` and `ELIX_LEVEL_0` through `ELIX_LEVEL_4`.

## Control Flow

`NEWLIB_CONFIGURE` starts by requiring the version macro definitions, then parses each supported `--enable` or `--disable` option with a strict `case` statement. Boolean options accept only `yes` or `no`; invalid values abort configuration with `AC_MSG_ERROR`. `newlib-elix-level` accepts levels `0` through `4`, defaulting to `0`.

The macro then computes `newlib_basedir` from `srcdir`, `with_target_subdir`, `with_multisrctop`, and its own path argument. This supports both in-source and out-of-source builds, including multilib target subdirectories. It also computes `abs_newlib_basedir` by changing into that directory and running `pwd`.

After path setup, the macro performs standard Autotools initialization: `AC_CANONICAL_HOST`, `AM_INIT_AUTOMAKE([foreign no-installinfo no-dist no-define subdir-objects 1.15.1])`, maintainer mode, silent rules, `AC_NO_EXECUTABLES`, compiler/preprocessor/assembler/archive tools, `ranlib`, and `readelf`. It requires install and awk discovery once so Automake does not expand duplicate checks.

The pivotal integration step is sourcing `${newlib_basedir}/configure.host`. That shell fragment maps the canonical host and the parsed options into target-specific variables such as `newlib_cflags`, `noinclude`, directory selections, object-prefix state, and warnings. The macro then publishes those values through `AC_SUBST` and defines EL/IX and syscall conditionals for Automake.

At the end, it emits any `newlib_msg_warn` warning and hard-codes `OBJEXT=o`. This deliberately avoids normal `AC_OBJEXT` behavior because Newlib uses the target platform's `oext` logic in `configure.host`, but the Makefile-facing object suffix is fixed to `o` here.

## Dependencies

- Autoconf primitives: `AC_DEFUN`, `m4_define`, `AC_REQUIRE`, `AC_ARG_ENABLE`, `AC_MSG_ERROR`, `AC_MSG_WARN`, `AC_SUBST`, `AC_CANONICAL_HOST`, `AC_NO_EXECUTABLES`, `AC_PROG_CC`, `AC_PROG_CPP`, `AC_PROG_RANLIB`, `AC_CHECK_TOOL`, `AC_PROG_INSTALL`, and `AC_PROG_AWK`.
- Automake macros: `AM_INIT_AUTOMAKE`, `AM_MAINTAINER_MODE`, `AM_SILENT_RULES`, `AM_PROG_AS`, `AM_PROG_AR`, and `AM_CONDITIONAL`.
- The top-level Newlib host policy file `${newlib_basedir}/configure.host`, which is sourced as shell code and is therefore part of this macro's runtime contract.
- Top-level multilib variables passed in by GCC/newlib build orchestration: `with_target_subdir`, `with_multisrctop`, and `with_multisubdir`.

## Integration Points

Subdirectory `configure.in` files call `NEWLIB_CONFIGURE` to inherit common Newlib option parsing and target setup. The macro's substitutions feed generated `Makefile.in` templates through `@NEWLIB_CFLAGS@`, `@NO_INCLUDE_LIST@`, directory variables, and object suffix state. Its Automake conditionals gate syscalls and EL/IX source inclusion in Makefile fragments.

The file is also included by `sources/newlib-cygwin/newlib/aclocal.m4`, so `autoreconf` or `aclocal` can see the Newlib-specific macros alongside Automake's generated macro definitions. Any change to this file can require regenerating downstream `configure` scripts for affected Newlib subdirectories.

`configure.host` is the main target-specialization boundary. `acinclude.m4` parses generic feature requests, while `configure.host` decides how those requests map to a target's machine, system, C flags, warnings, include exclusions, and syscall support.

## Risks

- The file uses shell sourcing for `configure.host`; syntax errors, unexpected variable names, or path computation bugs there directly break configuration.
- Option defaults are part of Newlib's ABI and footprint contract. For example, changing defaults for multithreading, floating-point I/O, supplied syscalls, or EL/IX level can silently change built libraries.
- The `newlib_iconv` option preserves an existing `newlib_iconv` value if already set. That makes it sensitive to environment or earlier macro state and should be changed only with care.
- `abs_newlib_basedir` depends on `cd "${newlib_basedir}"`; a wrong relative path fails during configure before Makefile generation.
- The hard-coded `OBJEXT=o` is intentional. Replacing it with ordinary Autoconf object-extension detection could conflict with Newlib's target and multilib assumptions.
- Since the macros are consumed at M4 generation time and shell configure time, quoting mistakes can produce delayed failures that only appear after regenerating configure scripts.

## Test and Build Signals

- Strong signals are successful regeneration of configure scripts with the repository's expected Autoconf and Automake versions, followed by running the relevant Newlib `configure` scripts for at least one representative target.
- Configure logs should show expected parsing for each supported option and should reject invalid option values such as non-boolean `--enable-newlib-multithread=maybe` or out-of-range `--enable-newlib-elix-level=5`.
- Generated Makefiles should contain correct substitutions for `NEWLIB_CFLAGS`, `NO_INCLUDE_LIST`, machine/system directories, `OBJEXT`, and the EL/IX and syscall conditionals.
- Cross-build smoke tests should verify that `configure.host` is found in in-source, out-of-source, and multilib subdirectory builds.
- Because this file affects configury rather than runtime code, failures usually surface as `configure` errors, missing generated Makefile variables, incorrect source inclusion, or target-specific compile failures.
