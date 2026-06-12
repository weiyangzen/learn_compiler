# Research: sources/newlib-cygwin/libgloss/configure.ac

## Purpose

`configure.ac` is the authoritative Autoconf source for libgloss configuration. It declares package initialization, command-line options, target selection, feature probes, makefile fragment substitutions, multilib support, and output generation used to produce the generated `configure` script.

## Important APIs and Data Structures

- Autoconf and Automake macros include `AC_INIT`, `AC_CONFIG_HEADER`, `AC_ARG_ENABLE`, `AM_CONDITIONAL`, `AC_CANONICAL_SYSTEM`, `AM_INIT_AUTOMAKE`, `AC_NO_EXECUTABLES`, `AC_PROG_CC`, `AM_PROG_AS`, `AM_PROG_AR`, `AC_CHECK_TOOL`, `AC_CACHE_CHECK`, `AC_DEFINE`, `AC_SUBST`, `AC_SUBST_FILE`, `AM_ENABLE_MULTILIB`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- Target-selection state uses shell variables such as `config_cr16`, `config_libnosys`, `config_testsuite`, `subdirs`, `host_makefile_frag`, and `target_makefile_frag`.
- The non-recursive port list in `m4_foreach_w` generates `CONFIG_*` Automake conditionals, including `CONFIG_CR16`.
- Feature cache variables capture ELF format, assembler directive support, section attributes, symbol prefix, and compiler system include directories.

## Control Flow

The file starts by defining package metadata and rejecting shared-library expectations for cross compilation. It parses `--disable-newlib-supplied-syscalls`, sets documentation and multilib-subdirectory conditionals, and establishes default recursive and makefile-fragment state.

A large target `case` maps target triples to either non-recursive `config_*` booleans or legacy recursive `AC_CONFIG_FILES` subdirectories. The `cr16-*-*` branch sets `config_cr16=true`. The `m4_foreach_w` block turns those booleans into Automake conditionals. Later sections find compiler and binutils tools, define GNU LD and ELF-related macros, probe assembler and compiler capabilities, include per-port `acinclude.m4` fragments, adjusts `CC` to use compiler-owned include directories with `-nostdinc`, emits makefile fragment substitutions, applies multilib support, and outputs the top-level `Makefile`.

## Dependencies

This file depends on the Autoconf and Automake macro sets, m4, parent-directory configure helpers, libgloss `config/*.mh` and `config/*.mt` fragments, and several target-specific `acinclude.m4` files. It assumes cross-toolchain commands can compile small test snippets even though `AC_NO_EXECUTABLES` prevents executable link requirements.

## Integration Points

Regenerating `configure` from this file controls whether CR16 is built by the top-level libgloss non-recursive Automake setup. The `CONFIG_CR16` conditional connects directly to CR16 makefile fragments. `MAY_SUPPLY_SYSCALLS`, `HAVE_DOC`, `HAVE_MULTISUBDIR`, and feature macros are consumed by generated makefiles and C sources across libgloss.

## Risks

Target matching is order-sensitive; broad patterns can shadow narrower ports. Generated `configure` must be regenerated after edits or build behavior will diverge from source. The `AM_CONDITIONAL` list must stay synchronized with converted non-recursive ports. The compiler include search rewrite can affect all subsequent compilation if `CC -print-file-name` returns unexpected paths.

## Test and Build Signals

Signals include successful Autoconf regeneration, `configure` containing the `cr16-*-*` branch and `CONFIG_CR16` substitutions, successful configure runs for CR16 and representative non-CR16 targets, and a generated `Makefile` that includes the expected makefile fragments and multilib rules.
