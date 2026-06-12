# Research: sources/valgrind/none/tests/s390x/clcl.c

**Purpose:** This file tests s390x `clcl` compare-logical-long behavior, including padding, register update semantics, unused register bits, and condition-code results.

**Important APIs/data structures:** `clcl_t` abstracts final addresses, lengths, pad byte, and condition code. `clcl_regs` stores raw register contents. Core functions are `do_clcl`, `result_from_regs`, `clcl`, and `run_test`.

**Control flow:** `main()` runs nine groups covering zero lengths, single-byte comparisons, pad-byte comparisons, unsigned pad behavior, buffer-vs-pad, equal/different buffer lengths, and differences at first/last bytes. `clcl()` runs each case twice with unused register bits set to 0 and 1, then compares invariant result fields.

**Dependencies:** It includes assert, stdint, inttypes, stdio, and uses s390x inline assembly with registers 2/3 and 4/5, looping on `jo` until completion.

**Integration points:** The source comment says golden logs were obtained natively. This file provides high-detail semantic coverage for Valgrind's implementation of a complex string instruction.

**Risks:** Register packing is delicate: lengths are 24-bit fields and the pad byte lives in bits 24-31 of the second length register. The test prints diagnostics rather than failing by exit status. Address-difference outputs must be stable for expected logs.

**Test/build signals:** Passing output contains group headers and stable `cc`, remaining lengths, and address diffs without `FAIL` messages. Failures show unused-bit modification, pad corruption, or mismatched result fields.
