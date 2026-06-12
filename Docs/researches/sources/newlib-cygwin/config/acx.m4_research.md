# Research: sources/newlib-cygwin/config/acx.m4

## Purpose
`config/acx.m4` defines top-level GCC/newlib Autoconf utility macros for Canadian cross builds, tool discovery, directory naming, target tool selection, Ada support checks, bootstrap comparison support, package version strings, and Cygwin shell validation.

## Important APIs/data structures
Key macros include `ACX_NONCANONICAL_BUILD`, `ACX_NONCANONICAL_HOST`, `ACX_NONCANONICAL_TARGET`, `GCC_TOPLEV_SUBDIRS`, `NCN_STRICT_CHECK_TOOLS`, `NCN_STRICT_CHECK_TARGET_TOOLS`, `ACX_PATH_SEP`, `ACX_TOOL_DIRS`, `ACX_HAVE_GCC_FOR_TARGET`, `ACX_CHECK_INSTALLED_TARGET_TOOL`, `ACX_PROG_GNAT`, `ACX_PROG_CMP_IGNORE_INITIAL`, `ACX_HEADER_STRING`, `ACX_HEADER_STDBOOL`, `ACX_PROG_LN`, `GCC_TARGET_TOOL`, `ACX_CHECK_PROG_VER`, `ACX_PKGVERSION`, `ACX_BUGURL`, and `ACX_CHECK_CYGWIN_CAT_WORKS`.

## Control flow
The macros canonicalize aliases into noncanonical names for user-facing subdirectories, compute build/host/target subdirectory names, search prefixed tools before unprefixed ones when crossing, probe compiler and utility behavior, and export substitutions used by generated makefiles.

## Dependencies
It depends on Autoconf canonicalization, shell tools, GCC target drivers, binutils, `cmp`, `ln`, and optional GNAT tools. Several macros require variables set by top-level configure logic, such as `configdirs`, `enable_languages`, and `with_build_time_tools`.

## Integration points
This file feeds `Makefile.tpl` substitutions for `build_subdir`, `host_subdir`, `target_subdir`, target tool variables, compare commands, bug-report strings, and package version text.

## Risks
Tool lookup order is critical in cross builds; choosing an unprefixed host tool can corrupt target outputs. The macros mix Autoconf caching, shell assignment, and make substitution, so variable naming mistakes are high impact.

## Test/build signals
Configure logs should show expected tool choices, GNAT availability, compare method, and subdirectory substitutions. Canadian cross and bootstrap builds are the strongest validation.
