# Research: sources/valgrind/none/tests/s390x/cksm.c

**Purpose:** This file tests the s390x `cksm` checksum instruction by comparing instruction results against a hand-written checksum implementation across word-aligned and partial-byte lengths.

**Important APIs/data structures:** Global `uint32_t data[64]` holds test buffers. `cksm_t` records resulting address, length, sum, and condition code. Important functions are `cksm_by_insn`, `cksm_by_hand`, `compare_results`, and `run_test`.

**Control flow:** `main()` defines eleven test cases covering no carry, carry, multiword accumulation, zero length with NULL pointer, and 1/2/3-byte tail lengths with and without carry. Each case calls `run_test()`, which computes both implementations and reports any mismatches.

**Dependencies:** It includes `test.h` for `get_cc()`, stdint/inttypes/stdio, and uses s390x inline assembly looping on `jo` until `cksm` completes. Register 2 stores the current buffer address and register 3 stores length.

**Integration points:** Registered as a check program in `Makefile.am`, with separate `.vgtest` and stderr expected files. It validates both instruction semantics and Valgrind's update of address/length registers.

**Risks:** The hand algorithm must match architecture endianness and partial-word rules. A zero-length NULL pointer case is intentionally sensitive: any attempted load would fault. The test prints failures but continues, relying on expected-output comparison rather than nonzero exit.

**Test/build signals:** Passing execution produces no `FAIL` lines. Failures appear as printed mismatches in sum, address, length, condition code, or expected sums.
