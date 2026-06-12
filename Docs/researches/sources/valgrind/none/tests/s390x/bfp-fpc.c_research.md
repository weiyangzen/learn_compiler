# Research: sources/valgrind/none/tests/s390x/bfp-fpc.c

**Purpose:** This file tests s390x floating-point-control register operations, especially setting and reading BFP rounding modes through `SFPC`, `STFPC`, `EFPC`, `SRNM`, `SRNMB`, and `LFPC`.

**Important APIs/data structures:** `sfpc()` sets the FPC via an opcode macro. `get_rounding_mode()` reads FPC using both `stfpc` and `efpc` and asserts consistency. Macros `srnm` and `srnmb` execute storage-address rounding-mode instructions with base/displacement operands.

**Control flow:** `main()` checks the initial rounding mode, iterates FPC mode changes through `SFPC`, tests `SRNM` using base registers and displacement values, tests `SRNMB` similarly including mode 7, checks address-addition/masking details, and finally tests storing/modifying/loading FPC via `STFPC`/`LFPC`.

**Dependencies:** It includes `opcodes.h` for `SFPC`, `rounding.h` for constants, and standard assert/stdint/stdio headers. `Makefile.am` builds it with `-march=arch9`.

**Integration points:** This is the FPC state-management complement to BFP arithmetic/convert tests. It validates guest-state accesses and rounding-mode instructions under Valgrind's s390x frontend.

**Risks:** The test assumes the default rounding mode is nearest-even. It modifies process FPC state and relies on restoration only by later test steps/process exit. Inline assembly constraints for FPC memory operands are architecture-specific.

**Test/build signals:** Passing output shows each requested rounding mode followed by the observed mode. Assertion failures indicate FPC read inconsistency or unexpected initial state; stdout diffs indicate instruction semantic regressions.
