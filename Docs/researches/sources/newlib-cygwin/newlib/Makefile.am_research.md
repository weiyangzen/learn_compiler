# Research: sources/newlib-cygwin/newlib/Makefile.am

## Purpose
`newlib/Makefile.am` is the Automake input for building and installing Newlib's top-level target libraries and generated support files. It coordinates `libc.a`, `libm.a`, `libg.a`, startup objects, multilib copies, target include staging, installation of headers, DejaGnu test setup, documentation hooks, and included component makefile fragments.

## Important APIs/Data Structures
Important Automake variables include `AUTOMAKE_OPTIONS = dejagnu`, `ACLOCAL_AMFLAGS`, accumulating lists such as `CLEANFILES`, `EXTRA_DIST`, `PHONY`, `noinst_DATA`, and `INSTALL_DATA_LOCAL`, and library targets in `toollib_LIBRARIES`. `AM_MAKEFLAGS` and `FLAGS_TO_PASS` explicitly propagate toolchain, install, multilib, and test variables to recursive make invocations.

The file defines `MATHDIR` based on `NEWLIB_HW_FP`, `srcroot`, `tooldir`, and `toollibdir`. It provides per-directory/per-source flag lookup through `AM_CFLAGS`, `AM_CCASFLAGS`, `AM_CPPFLAGS`, and matching `libc_a_*`/`libm_a_*` variables. `MATHOBJS_IN_LIBC` lists math objects copied from `libm.a` into `libc.a`. `AWK_UNIQUE_OBJS` is an awk program that deduplicates archive object basenames while favoring later entries. `rwildcard` recursively finds headers for staging and install rules.

## Control Flow
The build initializes library lists for `libm.a` and `libc.a`, plus `libg.a` as non-installed data. `stamp-libc-math-objects` extracts selected objects from `libm.a` into `libc/`. `libc.a` and `libm.a` rules remove old archives, dedupe object lists through `AWK_UNIQUE_OBJS`, create archives with `$(AR)`, and run `$(RANLIB)`. `libg.a` is a hard link or copy of `libc.a`.

When multilib output is enabled, `$(BUILD_MULTISUBDIR)` is created and startup objects/libraries are linked or copied into that subdirectory. Startup object rules for `crt0.o` and `crt1.o` depend on configured source object paths and `stmp-targ-include`.

The `stmp-targ-include` rule rebuilds `targ-include`, creates `sys`, `machine`, and `bits` subdirectories, copies configured machine/system headers, recursively stages include trees, and touches the stamp. `install-data-local` installs libraries, creates `libg.a`, and for the primary multilib installs public headers into `$(tooldir)/include`, including machine, rpc, ssp, sys, bits, and configured system/machine overlays while removing entries in `NO_INCLUDE_LIST`.

Testing flow generates `site.exp`, copies it into `testsuite`, resolves in-tree or system `expect` and `runtest`, then invokes DejaGnu when available. Documentation and component build content is pulled in through `doc/Makefile.inc`, `libc/Makefile.inc`, and `libm/Makefile.inc`.

## Dependencies
The Makefile depends on Automake, GNU make features such as `$(call ...)`, `$(foreach ...)`, `$(wildcard ...)`, and `$(subst ...)`, shell commands, `awk`, `sed`, `cp`, `ln`, `rm`, `mkdir`, `AR`, `RANLIB`, and configured toolchain variables. It includes `../multilib.am`, `libc/Makefile.inc`, `libm/Makefile.inc`, and conditionally `doc/Makefile.inc`. `CONFIG_STATUS_DEPENDENCIES` names `$(newlib_basedir)/configure.host`.

## Integration Points
This file is the top-level Newlib library integration surface for Automake. It receives configuration variables such as `machine_dir`, `shared_machine_dir`, `sys_dir`, `CRT0`, `CRT1`, `MULTISUBDIR`, `MULTIBUILDTOP`, `DEJATOOL`, and `VERSION`. It exposes install behavior to the broader toolchain layout through `tooldir` and `toollibdir`, and it delegates detailed source lists and object definitions to the included libc/libm make fragments.

## Risks
Archive construction depends on basename deduplication; an awk behavior difference could change object ordering or override choices. Header staging removes and rebuilds `targ-include`, so interrupted builds can leave a missing include tree until the stamp is rebuilt. Many install loops tolerate absent glob matches with `if [ -f ... ]`, but recursive wildcard and path rewriting assume conventional source layout. Hard-link fallbacks to copy are handled, but install/link steps can still fail on permission or filesystem constraints. The explicit `AM_MAKEFLAGS` workaround indicates sensitivity to inherited make variable expansion.

## Test/Build Signals
Build signals include successful generation of `Makefile.in` from Automake, successful `libm.a`, `stamp-libc-math-objects`, `libc.a`, and `libg.a` targets, and a populated `targ-include` with `newlib.h` and `_newlib_version.h`. Install signals include headers under `$(tooldir)/include` and a `libg.a` linked or copied beside `libc.a`. Test signals include a generated `site.exp`, a copied `testsuite/site.exp`, discovered `expect`/`runtest`, and `check-DEJAGNU` running the configured DejaGnu tool when available.
