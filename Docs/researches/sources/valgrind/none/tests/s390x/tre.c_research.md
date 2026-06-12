# Research: sources/valgrind/none/tests/s390x/tre.c

## Purpose
Exercises `tre` translate-and-test behavior, including address/length updates, table stability, test-byte preservation, and CC results for found/not-found cases.

## Important APIs/Data Structures
`tre_regs` records updated address, remaining length, table address, test byte, and CC. `tre()` binds operands to architected registers, emits `tre`, extracts CC, and returns the register snapshot. `buff[40]` is the mutable string buffer.

## Control Flow
`main()` runs zero-length tests, then fills `buff` with lowercase, uppercase, and digit inputs and calls `run_test()` with different translation tables and test bytes.

## Dependencies
Uses standard headers plus `table.h` for `touppercase` and `tolowercase`. Requires inline s390x assembly and register binding to r0, r2, r3, and r4.

## Integration Points
Part of the s390x translation-instruction tests, checking both data transformation and architectural register side effects after partial completion.

## Risks
The test prints diagnostics instead of hard failing for register-update mismatches. Correctness depends on byte-level table contents and exact CC semantics for translated test-byte matches.

## Test/Build Signals
Passing output includes expected CC values and strings, with no diagnostic lines about changed table/test registers or bad address/length updates.
