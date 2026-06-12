# Research: sources/newlib-cygwin/libgloss/configure

## Purpose

`configure` is the generated GNU Autoconf entry point for configuring the `libgloss` package. It detects the build, host, and target environment, expands `configure.ac` logic into portable shell, chooses target-specific libgloss ports such as CR16, prepares Automake conditionals, and emits `config.h`, `Makefile`, and selected recursive subdirectory Makefiles.

## Important APIs and Data Structures

- Shell variables such as `target`, `target_cpu`, `subdirs`, `config_testsuite`, `config_libnosys`, `host_makefile_frag`, and `target_makefile_frag` drive package layout.
- Automake conditional substitutions are represented by `*_TRUE` and `*_FALSE` variables, including `CONFIG_CR16_TRUE`, `CONFIG_LIBNOSYS_TRUE`, `HAVE_DOC_TRUE`, and `MAY_SUPPLY_SYSCALLS_TRUE`.
- Autoconf cache variables include `libc_cv_is_elf`, `libc_cv_asm_previous_directive`, `libc_cv_asm_popsection_directive`, `libc_cv_section_attributes`, `libc_cv_symbol_prefix`, and `libc_cv_compiler_isystem`.
- Generated config machinery uses `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `CONFIG_STATUS`, `config.h`, and `Makefile`.

## Control Flow

The script first initializes a portable shell runtime, parses command-line options and environment, validates the cache, and finds auxiliary scripts in the parent directory. It handles `--enable-newlib-supplied-syscalls`, warns if shared libraries are requested, and computes whether documentation and multilib subdirectories should be active.

The central target `case` sets `config_*` booleans. For `cr16-*-*`, it sets `config_cr16=true`; later this becomes the `CONFIG_CR16_*` Automake conditional used by the generated `Makefile` to include CR16 fragments. After compiler and binutils checks, the script runs format and assembler feature probes, sets tool variables, includes target-specific substituted values generated from m4 includes, configures compiler include search handling, enables multilib by default, and writes outputs through `config.status`.

## Dependencies

The script depends on a POSIX-compatible shell, Autoconf 2.69 generated support code, Automake substitution conventions, parent-directory helper scripts such as `install-sh`, `config.guess`, and `config.sub`, and the configured cross tools (`CC`, `LD`, `AR`, `RANLIB`, `OBJCOPY`, and `OBJDUMP`). It also depends on makefile fragment paths under `config/` and on source-side m4 include output that was expanded when this file was generated.

## Integration Points

The output `Makefile` consumes the `CONFIG_CR16` conditional and related variables to decide whether `cr16/Makefile.inc` content participates in the non-recursive build. `config.h` receives feature macros such as `HAVE_GNU_LD`, `HAVE_ELF`, and assembler directive support. Recursive subdirectory configuration is still used for older ports recorded in `subdirs`, while CR16 is part of the non-recursive Automake conversion.

## Risks

Because this file is generated, manual edits can be lost the next time Autoconf regenerates it from `configure.ac`. The generated shell has many portability paths; changing variables without preserving quoting and cache semantics can break unusual shells or cross builds. CR16 enablement depends on the target tuple matching `cr16-*-*`; a tuple spelling change would silently omit the CR16 port. The `CC="$CC -nostdinc ..."` mutation affects later compile tests and can expose toolchain search path problems.

## Test and Build Signals

Useful signals are a successful `./configure --target=cr16-...` run, `CONFIG_CR16_TRUE` being uncommented in generated `config.status` substitutions, `config.h` generation, and a `Makefile` that includes the CR16 libgloss objects. Negative signals include cache corruption errors, missing auxiliary scripts, failed compiler feature probes, or CR16 objects not appearing in the configured build plan.
