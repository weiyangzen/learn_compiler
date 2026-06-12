# Research: sources/yasm/modules/parsers/nasm/tests/nasm_test.sh

Purpose: Runs NASM parser regressions through out_test.sh with default binary output.

Important APIs/data structures: The script is a shell wrapper around `${srcdir}/out_test.sh`. Its arguments encode suite name, fixture directory, human-readable description, assembler flags, and expected output suffix.

Control flow: The script passes -f bin and no explicit parser flag because NASM is the default syntax for these tests. It exits with the delegated script status, so the harness receives pass/fail directly from output comparison.

Dependencies: Depends on `out_test.sh`, the listed fixture directory, matching `.asm` inputs, and expected `.hex`/`.errwarn` files distributed by the corresponding Makefile include.

Integration points: Build metadata adds this script to `TESTS`, making it the executable bridge between Automake test running and parser/preprocessor regression fixtures.

Risks: A wrong fixture directory, parser flag, output format, or suffix would make the suite silently test the wrong contract. The wrapper also assumes `srcdir` is set by the test harness.

Test/build signals: It validates .hex/.errwarn files listed by the NASM tests Makefile include. Script body: `#! /bin/sh
${srcdir}/out_test.sh nasm_test modules/parsers/nasm/tests "nasm-compat parser" "-f bin" ""
exit $?`.
