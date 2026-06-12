# Research: sources/valgrind/none/tests/s390x/bfp-tdc.c

**Purpose:** This file tests s390x BFP Test Data Class instructions (`tceb`, `tcdb`, `tcxb`) across zero, normal, subnormal, infinity, quiet NaN, and signaling NaN classes where available.

**Important APIs/data structures:** Bitmask constants define class selectors. `whatsit[]` maps masks to labels. The `TDC` macro executes a test-data-class instruction and returns the condition code. `do_tceb`, `do_tcdb`, and `do_tcxb` iterate masks for float, double, and long double values.

**Control flow:** `main()` asserts 16-byte `long double`, then runs 32-bit, 64-bit, and 128-bit sections over positive/negative zero, normal values, NaNs, infinities, signaling NaNs, and subnormals for 32/64-bit. 128-bit subnormal checks are disabled with a comment.

**Dependencies:** It includes `<math.h>`, `<float.h>`, and `<assert.h>`, and uses GCC builtins for signaling NaNs. It depends on s390x inline assembly for TDC instructions.

**Integration points:** Conditionally built by `Makefile.am` with 128-bit long-double support. It exercises classification condition-code behavior not covered by one-to-one BFP emission tests.

**Risks:** The `whatsit` table text contains typos and has both subnormal entries using `SUBNORM_N`, even the "positive" entry, which may be intentional golden behavior or a bug requiring care. The file comments acknowledge missing 128-bit subnormal coverage.

**Test/build signals:** Passing output lists only masks where condition code equals 1 for each value. Failures appear as assertion failure, unsupported signaling NaN builtins/instructions, or stdout classification diffs.
