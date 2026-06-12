# Research: sources/yasm/modules/parsers/tasm/tests/exe/tasm_exe_test.sh

Purpose: Runs the TASM DOS EXE subset through out_test.sh with -f dosexe -p tasm.

Important APIs/data structures: The script is a shell wrapper around `${srcdir}/out_test.sh`. Its arguments encode suite name, fixture directory, human-readable description, assembler flags, and expected output suffix.

Control flow: The script targets modules/parsers/tasm/tests/exe and compares executable-format output. It exits with the delegated script status, so the harness receives pass/fail directly from output comparison.

Dependencies: Depends on `out_test.sh`, the listed fixture directory, matching `.asm` inputs, and expected `.hex`/`.errwarn` files distributed by the corresponding Makefile include.

Integration points: Build metadata adds this script to `TESTS`, making it the executable bridge between Automake test running and parser/preprocessor regression fixtures.

Risks: A wrong fixture directory, parser flag, output format, or suffix would make the suite silently test the wrong contract. The wrapper also assumes `srcdir` is set by the test harness.

Test/build signals: It verifies TASM parser integration with dosexe object output. Script body: `#! /bin/sh
${srcdir}/out_test.sh tasm_test modules/parsers/tasm/tests/exe "tasm-compat parser" "-f dosexe -p tasm" ""
exit $?`.
