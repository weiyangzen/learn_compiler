# Research: sources/yasm/modules/parsers/gas/tests/bin/gas_bin_test.sh

Purpose: Runs the GAS binary-output regression directory through out_test.sh with -f bin -p gas.

Important APIs/data structures: The script is a shell wrapper around `${srcdir}/out_test.sh`. Its arguments encode suite name, fixture directory, human-readable description, assembler flags, and expected output suffix.

Control flow: The script delegates case discovery and output comparison to out_test.sh, scoped to modules/parsers/gas/tests/bin. It exits with the delegated script status, so the harness receives pass/fail directly from output comparison.

Dependencies: Depends on `out_test.sh`, the listed fixture directory, matching `.asm` inputs, and expected `.hex`/`.errwarn` files distributed by the corresponding Makefile include.

Integration points: Build metadata adds this script to `TESTS`, making it the executable bridge between Automake test running and parser/preprocessor regression fixtures.

Risks: A wrong fixture directory, parser flag, output format, or suffix would make the suite silently test the wrong contract. The wrapper also assumes `srcdir` is set by the test harness.

Test/build signals: It is registered by the bin Makefile include and validates .hex/.errwarn expectations for GAS-preprocessor features. Script body: `#! /bin/sh
${srcdir}/out_test.sh gas_bin_test modules/parsers/gas/tests/bin "gas-compat parser bin output" "-f bin -p gas" ""
exit $?`.
