# Research: sources/valgrind/none/tests/s390x/Makefile.am

**Purpose:** This automake fragment defines the s390x `none` tool instruction-test programs, generated/distributed test artifacts, and per-test compiler flags for Valgrind's testsuite.

**Important APIs/data structures:** The key automake variables are `dist_noinst_SCRIPTS`, `INSN_TESTS`, `check_PROGRAMS`, `noinst_HEADERS`, `EXTRA_DIST`, `AM_CFLAGS`, `AM_CXXFLAGS`, `AM_CCASFLAGS`, and per-program `_CFLAGS`/`_LDADD` settings. Conditional blocks `HAS_MLONG_DOUBLE_128` and `COMPILER_IS_CLANG` gate long-double BFP tests.

**Control flow:** Automake includes `Makefile.tool-tests.am`, builds `INSN_TESTS` plus extra programs such as `allexec`, `cksm`, `flogr`, and `op00`, distributes expected stdout/stderr/vgtest artifacts, and applies architecture-specific flags for vector, BFP, and execution tests.

**Dependencies:** It depends on top-level Valgrind automake infrastructure, generated configure substitutions such as `@FLAG_M64@`, `@FLAG_MLONG_DOUBLE_128@`, and `@FLAG_W_NO_NONNULL@`, plus the source/header files listed in the same s390x test directory.

**Integration points:** This file is the build registration point for many listed source files. It decides which tests are built and which expected-output files are distributed, and it connects tests requiring `-march=z13`, `-march=arch9`, pthreads, or 128-bit `long double` to the right compiler options.

**Risks:** Misspelled program names or missing expected artifacts break `make check` packaging. The comment says `-mlong-souble-128`, a typo in prose, but the variable names still use the intended long-double flag. Conditional inclusion can hide BFP test coverage on compilers without 128-bit `long double` support.

**Test/build signals:** Successful automake generation and `make check` should build all enabled `check_PROGRAMS` and find matching `.vgtest`, `.stdout.exp`, and `.stderr.exp` files. Build failures usually point to unsupported architecture flags or missing conditional configure values.
