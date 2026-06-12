# Research: sources/valgrind/VEX/auxprogs/genoffsets.c

## Purpose
`genoffsets.c` is a compile-time generator for guest-state offset macros. It is compiled to assembly, not executed, so offset constants can be extracted even during cross-compilation and written into `pub/libvex_guest_offsets.h`.

## Important APIs/Data Structures
- `my_offsetof(type, field)` computes a field offset from a null pointer expression.
- `GENOFFSET(StructUppercase, structLowercase, fieldname)` emits inline assembly containing `#define OFFSET_<arch>_<field> xyzzy<constant>`.
- `foo(void)` is marked `noinline` and contains all `GENOFFSET` invocations.
- Included public guest-state structures: `VexGuestX86State`, `VexGuestAMD64State`, `VexGuestPPC32State`, `VexGuestPPC64State`, `VexGuestARMState`, `VexGuestARM64State`, `VexGuestS390XState`, `VexGuestMIPS32State`, `VexGuestMIPS64State`, and `VexGuestRISCV64State`.

## Control Flow
No generated binary is run. The build compiles this file to assembly. Each `GENOFFSET` call forces the compiler to evaluate an offset as an immediate assembly operand and print it next to the marker `xyzzy`. The make rule then filters and edits those assembly lines into a C header of offset macros.

## Dependencies
It depends on `stdio.h` and VEX public guest-state headers. Its build behavior depends on the VEX makefile rule, compiler support for GCC-style inline assembly and immediate operands, and constant folding of the offset expression.

## Integration Points
`VEX/Makefile.am` uses this file to generate `pub/libvex_guest_offsets.h`. That generated header gives C/assembly code stable numeric offsets into guest-state structures without running target binaries during cross-compilation.

## Risks
- The custom `my_offsetof` relies on compile-time folding; the source comments acknowledge `__builtin_offsetof` would be safer on newer compilers.
- The output format is coupled to compiler assembly emission and the makefile's `grep`/`sed` pipeline.
- There are duplicate `GENOFFSET(..., r15)` entries for MIPS32 and MIPS64, which may be harmless duplicate defines or a sign of a missing `r16` offset.
- Adding fields to guest-state structures does not automatically generate offsets; this list must be updated manually.

## Test/Build Signals
The primary signal is successful generation of `pub/libvex_guest_offsets.h` during `make` in `VEX`. The generated header should contain expected `OFFSET_<arch>_<field>` macros for all listed registers, and cross-compilation should not attempt to execute any generated program.
