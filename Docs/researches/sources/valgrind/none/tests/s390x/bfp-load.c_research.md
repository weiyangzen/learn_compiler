# Research: sources/valgrind/none/tests/s390x/bfp-load.c

**Purpose:** This file tests s390x BFP load/test, load negative, load positive, load complement, and load-zero behavior across short, long, and extended BFP formats.

**Important APIs/data structures:** `LOADxxx` executes a one-operand floating-point load-style instruction, captures condition code, and prints input/output. `lzxr()` tests extended load-zero by initializing a `long double` buffer to `0xff`, executing `lzxr`, and printing the resulting bytes.

**Control flow:** `main()` asserts 16-byte `long double`, then runs sections for load-and-test, load-negative, load-positive, and load-complement across float, double, and long double values including zero, negative zero, normal numbers, NaNs, and infinities. It finishes with `lzxr()`.

**Dependencies:** It includes `<math.h>` for NaN/infinity values, `<assert.h>`, and s390x floating-point inline assembly.

**Integration points:** Conditionally built via `Makefile.am` when 128-bit long double is supported. It complements `bfp-emit.pl`, which excludes or maps some load instructions because they do not always emit one-to-one.

**Risks:** Byte printing in `lzxr()` is endian- and representation-sensitive, though this is an s390x-specific test. NaN formatting and sign-preservation behavior are golden-output sensitive. The test assumes `long double` maps to 128-bit BFP.

**Test/build signals:** Passing execution emits stable load transformation and condition-code traces plus a deterministic `lzxr` byte sequence. Failures include assertion failure, assembler rejection, or stdout diffs.
