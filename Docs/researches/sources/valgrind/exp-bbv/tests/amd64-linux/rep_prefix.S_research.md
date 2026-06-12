# Research: sources/valgrind/exp-bbv/tests/amd64-linux/rep_prefix.S

## Purpose
This amd64 assembly test verifies that exp-bbv counts x86 `rep`, `repe`, and `repne` string instructions as single retired instructions and avoids false positives for SSE opcodes that begin with `0xf2` or `0xf3`.

## Important APIs/data structures
The program defines sections for false-positive prefix checks, size-prefix ordering, load/store string instructions, moves, equality comparisons, inequality scan checks, error printing, and exit. It uses `buffer1`, `buffer2`, and `error_string` data.

## Control flow
The test first executes SSE2/pause instructions with `f2`/`f3` prefixes that should not be classified as `rep` string instructions. It then tests alternate prefix ordering for 16-bit loads, repeated stores/loads for 8/16/32/64-bit widths, repeated moves, `repe cmps*` equal comparisons, and `repne scas*` not-equal scans. Any semantic mismatch branches to `print_error`; otherwise it exits zero.

## Dependencies
It depends on amd64 Linux syscalls, SSE2-capable amd64 execution, and x86 string-instruction semantics. It is built freestanding and assumes fixed buffer labels are usable under the no-PIE test link mode.

## Integration points
This test targets exp-bbv's `get_inst_type()` prefix scanner and `per_instruction_BBV_rep()` handling. It is one of the main validation cases for the `REP_INSTRUCTION` path.

## Risks
Some `repne cmps*` checks are commented out as not implemented by Valgrind, so coverage is intentionally incomplete. Prefix decoding is sensitive to byte order and additional prefixes; adding new instruction cases in the tool may require extending this test.

## Test/build signals
The program should emit no `Error detected!` message and exit zero. Under exp-bbv, filtered stderr should show expected total and rep counts for the suite of string operations.
