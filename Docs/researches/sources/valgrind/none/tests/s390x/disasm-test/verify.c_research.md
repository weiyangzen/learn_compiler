# Research: sources/valgrind/none/tests/s390x/disasm-test/verify.c

## Purpose
`verify.c` checks generated instruction encodings against VEX disassembly and records whether VEX reports specification exceptions where expected.

## Important APIs/Data Structures
The main API is `verify_spec_exceptions(const opcode *opc, int gen_spec_exc_tests)`, returning `test_stats`. It consumes `opcode`, `objdump_file`, and `objdump_line` records, and uses `insn_bytes_as_string` to format bytes for diagnostics.

## Control Flow
For one opcode, it opens either `<mnemonic>-se.dump` or `<mnemonic>-no-se.dump`, creates the corresponding `.spec-exc` output, loops over objdump lines, calls `vex_disasm`, and compares the `spec_exc` flag with whether this run is supposed to contain exception cases.

## Dependencies
It depends on `objdump.h` for `read_objdump`/`release_objdump`, `vex.h` for VEX disassembly, and `main.h` for `verbose` and `error`. It uses standard I/O and string helpers.

## Integration Points
This is the bridge between generated assembler/object dumps and VEX's s390x decoder. The `.spec-exc` file becomes a side artifact listing encodings VEX classified as specification exceptions.

## Risks
The byte formatting buffer assumes even instruction byte counts and fixed maximum s390x instruction length. Missing dump files return zero stats, so callers must distinguish skipped input from a clean verification run.

## Test/Build Signals
Useful signals are generated `.spec-exc` files, `error` messages for unexpected or missing specification exceptions, and verbose counts of verified instructions. It builds only with the disasm-test support headers and VEX wrapper.
