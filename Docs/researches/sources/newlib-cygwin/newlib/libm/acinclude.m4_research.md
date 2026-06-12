# Research: sources/newlib-cygwin/newlib/libm/acinclude.m4

## Purpose
`libm/acinclude.m4` defines libm configure-time conditionals for machine-specific math directories and unconditionally includes subdirectory m4 fragments that may define their own automake conditionals.

## Important APIs/Data Structures
The file uses `m4_include`, `m4_foreach_w`, `m4_toupper`, and `AM_CONDITIONAL`. It creates conditionals named `HAVE_LIBM_MACHINE_<MACHINE>` for aarch64, amdgcn, arm, i386, mips, nds32, powerpc, pru, sparc, spu, riscv, x86_64, and xtensa.

## Control Flow
First it includes nds32 and xtensa `acinclude.m4` fragments regardless of selected machine. Then a macro loop emits one `AM_CONDITIONAL` per supported machine, comparing `${libm_machine_dir}` against the literal machine directory name.

## Dependencies
This file depends on autoconf/m4, automake's `AM_CONDITIONAL`, and the configure variable `libm_machine_dir`. It references `libm/machine/nds32/acinclude.m4` and `libm/machine/xtensa/acinclude.m4`.

## Integration Points
The generated conditionals are consumed by `libm/Makefile.inc` to include machine-specific `Makefile.inc` fragments. They determine which architecture overrides and long-double support directories are part of the libm build.

## Risks
Adding a machine in the makefile without adding it here leaves the automake conditional undefined. The unconditional includes mean broken nds32 or xtensa m4 fragments can break configure even for other targets. The string comparison must match the directory naming convention exactly.

## Test/Build Signals
Signals include successful `autoreconf` or configure generation, automake recognizing every `HAVE_LIBM_MACHINE_*` conditional used in makefiles, and target configurations selecting the expected machine directory.
