# Research: sources/make/bootstrap-funclib.sh

## Purpose
Shared shell function library implementing GNU Make's bootstrap, autopull, and autogen behavior.

## Important APIs/data structures
Key functions include `warnf_`, `warn_`, `die`, `check_exists`, `sort_ver`, `get_version`, `check_versions`, `check_build_prerequisites`, `prepare_GNULIB_SRCDIR`, `upgrade_bootstrap`, `find_tool`, `autopull`, `download_po_files`, `update_po_files`, `autogen`, `version_controlled_file`, `insert_if_absent`, `insert_vc_ignore`, and `symlink_to_dir`.  Configuration variables include `gnulib_modules`, `gnulib_files`, `gnulib_extra_files`, `bootstrap_sync`, `vc_ignore`, and gettext metadata.

## Control flow
The library initializes defaults, sources optional `bootstrap.conf`, derives the package name from `configure.ac`, then exposes phase functions.  `autopull` validates checkout/prerequisites, prepares gnulib, updates translations, configures merge drivers, and checks submodules.  `autogen` imports gettext/libtool/gnulib content, adjusts ignore files, removes dangling generated symlinks, runs `autoreconf`, installs auxiliary files, and emits gettext Makevars.

## Dependencies
Depends on portable POSIX shell utilities plus autoconf, automake, gnulib-tool, git, gettext/autopoint, autoreconf, sed, find, sort, comm, and checksum/download tools depending on options.

## Integration points
Sourced by `bootstrap`, `autopull.sh`, and `autogen.sh`; it centralizes all maintainer bootstrapping logic and hook points for package-specific customization.

## Risks
The script edits many generated and ignore files and has complex portability paths.  Version-detection and symlink-relative-path logic can fail on unusual systems, and network translation updates are intentionally mutable.

## Test/build signals
Successful `autopull` ends by directing the user to `./autogen.sh`; successful `autogen` directs the user to `./configure`.  Prerequisite failures, hook failures, and uninitialized submodules stop through `die`.
