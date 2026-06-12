# Research: sources/valgrind/none/tests/s390x/bfp-emit.pl

**Purpose:** This Perl script dynamically verifies that selected s390x BFP guest instructions appear once in Valgrind frontend trace output and once in emitted assembly trace output, accounting for known mnemonic mappings.

**Important APIs/data structures:** Important globals are `$rootdir`, `$runone`, `$valgrind`, `$valargs`, and `%insn_map`. Functions include `main`, `mapper`, `test_insn`, `check_valgrind_output`, `disect_insn`, `get_rootdir`, `header`, `error`, and `fatal`.

**Control flow:** `main()` enumerates BFP instruction groups, calls `test_insn()` for each mnemonic/operand string, and sometimes passes `mapper()` for cases where frontend or assembly mnemonics intentionally differ. `test_insn()` generates a tiny source via `auxprogs/s390-runone`, builds it, runs `vg-in-place --tool=none` with tracing, extracts relevant frontend/assembly lines, validates that exactly two lines were found, and deletes generated files on success.

**Dependencies:** It requires Perl with `strict`, `warnings`, and `Cwd::abs_path`. It depends on a Valgrind source/build root identifiable by an `AUTHORS` file, `auxprogs/s390-runone`, `vg-in-place`, and s390x toolchain support.

**Integration points:** `Makefile.am` distributes this script and its `.vgtest`/expected artifacts. The script is a meta-test for Valgrind's s390x BFP decoder and code emitter rather than a normal compiled C test.

**Risks:** The parser assumes trace section labels and instruction lines start in stable formats. The function name `disect_insn` is misspelled but used consistently. Generated files are removed only on success, leaving artifacts for debugging failures. Mnemonic mapping omissions can cause false negatives even when Valgrind behavior is intentional.

**Test/build signals:** Passing execution prints "Testing", "Frontend", and "Assembly" pairs for all enumerated instructions and exits `0`. Failures report missing/extra trace lines, build failures from `s390-runone`, inability to locate the root directory, or unexpected mnemonic mappings.
