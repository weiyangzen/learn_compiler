# Research: sources/valgrind/none/tests/s390x/bfp-convert.c

**Purpose:** This file tests condition-code behavior for s390x BFP convert-to-fixed and convert-to-logical instructions across source widths, destination widths, and rounding modes.

**Important APIs/data structures:** Opcode constants such as `CFEBR`, `CFDBR`, `CFXBR`, `CGEBR`, and `CLGXBR` identify `.insn rrf` encodings. Macros `convert_to_int` and `convert_to_logical` execute conversions and print the condition code. Convenience macros specialize every source/destination combination. Helper functions `set_rounding_mode`, `fpc_rtext`, `m3_rtext`, `convert_to_int_fpc_tests`, and `convert_to_logical_fpc_tests` organize rounding-mode sweeps. `values[]` supplies representative inputs.

**Control flow:** `main()` asserts 16-byte `long double`, then runs convert-to-int and convert-to-logical sections. For each section it tests rounding "per FPC" across FPC rounding modes and explicit M3 rounding across all valid non-reserved modes.

**Dependencies:** It includes `rounding.h` for rounding constants, `<math.h>` for `NAN`/`INFINITY`, fixed-width integer headers, and s390x inline assembly.

**Integration points:** The test is gated in `Makefile.am` on 128-bit long-double support. It fills a semantic gap noted in the source: `bfp-emit.pl` checks emission and convert-from forms, while this file checks condition codes for convert-to forms.

**Risks:** The code defines `CGDBR` as `0xb3a8`, matching `CGEBR`, which is notable and should be treated carefully before edits because expected output may encode current behavior. Rounding constants must align with architecture definitions in `rounding.h`. Output volume is high and golden-file sensitive.

**Test/build signals:** A passing run emits stable conversion/condition-code sections for both signed and logical conversions. Failures include long-double assertion failure, unsupported `.insn` encodings, or expected-output differences for `cc`.
