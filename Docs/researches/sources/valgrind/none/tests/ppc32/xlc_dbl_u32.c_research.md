# Research: sources/valgrind/none/tests/ppc32/xlc_dbl_u32.c

## Purpose

`xlc_dbl_u32.c` captures an XLC-generated PowerPC sequence for converting a `double` to an unsigned 32-bit integer in a floor-like style. It specifically checks that Valgrind handles the temporary floating-point rounding-mode change used by the generated assembly.

## Important APIs and Data Structures

- `extern unsigned int xlc_double_to_u32(double);` declares an assembly-defined function.
- A file-scope `asm()` block defines `xlc_double_to_u32`, including stack setup, `fabs`, `mffs`, `mtfsb1`, `lfs`, `fcmpu`, `fadd`, `mtfsf`, `stfd`, integer extraction, and return.
- `.const_dr` in `.rodata` supplies constants used by the XLC conversion sequence.
- `main()` calls `xlc_double_to_u32(0.7)` and prints `pass` if the result is zero.

## Control Flow

`main()` invokes the assembly routine with `0.7`. The routine saves FPSCR, changes a rounding bit with `mtfsb1`, adds a bias constant to the absolute value, restores FPSCR with `mtfsf`, stores the resulting double, and extracts integer words to form the unsigned result. For input `0.7`, correct rounding-mode handling yields `0`, so `main()` prints `pass`; any nonzero result prints `fail`.

## Dependencies

The file depends on PowerPC assembler syntax accepted inside GCC-style file-scope assembly, PPC floating-point registers and FPSCR instructions, ELF symbol directives, and standard I/O. It is architecture-specific and not portable to non-PPC targets.

## Integration Points

This is a Valgrind PPC regression for floating-point status/control emulation. It models real compiler output rather than hand-written C conversion logic, making it useful for validating Valgrind against code emitted by IBM XLC.

## Risks

The embedded assembly hard-codes stack layout, symbol directives, and instruction syntax. Toolchain differences in accepting `%rN` registers, `.type`, `.size`, or `.previous` can affect buildability. The test is narrowly tuned to rounding-mode behavior; changes in constants or FPSCR handling would undermine its purpose.

## Test and Build Signals

Successful builds produce a PPC executable defining `xlc_double_to_u32`. Runtime success is a single `pass` line. A `fail` line indicates incorrect emulation of the rounding-mode-sensitive conversion sequence or a build/runtime mismatch in the embedded assembly.
