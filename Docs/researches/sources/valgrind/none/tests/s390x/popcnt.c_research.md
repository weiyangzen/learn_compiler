# Research: sources/valgrind/none/tests/s390x/popcnt.c

## Purpose
`popcnt.c` tests s390x population count returning per-byte counts and condition-code status.

## Important APIs/Data Structures
The helper `check_popcnt(uint64_t in, uint64_t expected_result, int expected_cc)` executes the raw RRE encoding, compares output and condition code, and annotates mismatches.

## Control Flow
`main` checks zero, one, high bit, all ones, and a mixed pattern. Expected outputs encode the population count of each input byte.

## Dependencies
It uses standard I/O/integer headers and s390x `.insn rre` encoding for `popcnt`.

## Integration Points
This standalone none-tool test verifies both result bytes and zero/nonzero condition-code behavior.

## Risks
The printed input uses `%16lx` with `uint64_t`, which assumes `uint64_t` maps cleanly to `unsigned long` on the target ABI. Manual encoding must remain correct.

## Test/Build Signals
Successful lines have blank status fields instead of `ERR` markers for result and condition code.
