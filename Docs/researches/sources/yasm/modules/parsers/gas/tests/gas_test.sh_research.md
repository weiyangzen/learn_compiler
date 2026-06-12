# Research: sources/yasm/modules/parsers/gas/tests/gas_test.sh

Purpose: Runs the main GAS parser regression directory through out_test.sh with -f elf -p gas and .o output.

Important APIs/data structures: The script is a shell wrapper around `${srcdir}/out_test.sh`. Its arguments encode suite name, fixture directory, human-readable description, assembler flags, and expected output suffix.

Control flow: The script supplies the suite name, source directory, description, assembler flags, and object suffix. It exits with the delegated script status, so the harness receives pass/fail directly from output comparison.

Dependencies: Depends on `out_test.sh`, the listed fixture directory, matching `.asm` inputs, and expected `.hex`/`.errwarn` files distributed by the corresponding Makefile include.

Integration points: Build metadata adds this script to `TESTS`, making it the executable bridge between Automake test running and parser/preprocessor regression fixtures.

Risks: A wrong fixture directory, parser flag, output format, or suffix would make the suite silently test the wrong contract. The wrapper also assumes `srcdir` is set by the test harness.

Test/build signals: It is the Automake TESTS entry for ELF-oriented GAS parser coverage. Script body: `#! /bin/sh
${srcdir}/out_test.sh gas_test modules/parsers/gas/tests "gas-compat parser" "-f elf -p gas" ".o"
exit $?`.
