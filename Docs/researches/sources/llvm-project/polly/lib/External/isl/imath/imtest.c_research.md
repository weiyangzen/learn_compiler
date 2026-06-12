# Research: sources/llvm-project/polly/lib/External/isl/imath/imtest.c

## Purpose
`imtest.c` is the top-level table-driven test runner for the imath library. It reads test-case files or stdin, parses each nonblank test line, dispatches to the corresponding handler in `imdrover.c`, and prints per-test and summary results.

## Important APIs and Data Structures
The local `test_t` table maps string codes such as `add`, `div`, `emod`, `qadd`, `qtodec`, and `isprime` to expected input/output counts and `test_f` handlers. `g_line` is the shared line buffer. Core functions include `process_file`, `read_line`, `trim_line`, `is_blank`, `parse_line`, `count_fields`, `parse_fields`, `run_test`, `find_test`, `free_test`, and `error_string`.

## Control Flow
`main` calls `init_testing`, then processes stdin or each provided file. `process_file` reads significant lines, parses `code:inputs:outputs`, dispatches through `run_test`, tracks failed and broken tests, and writes a final summary with elapsed CPU time. `run_test` verifies the test code and field counts, invokes the handler, and maps handler failures to result-code or failure output.

## Dependencies
It depends on standard C headers, `imath.h`, and `imdrover.h`. Handler implementations come from `imdrover.c`, which also borrows `trim_line`.

## Integration Points
This file is the command driver for the `.tc` test suite. It integrates the textual test format with all handler functions declared in `imdrover.h`.

## Risks
The parser is simple and destructive: it mutates the line buffer in place and uses comma splitting without escaping. The static line buffer has a fixed `LINE_MAX` of 4096. The `error_string` helper indexes a small static array by absolute result code, so unexpected codes can be unsafe if not constrained.

## Test and Build Signals
A successful run prints `OK` lines and a final summary of passed, failed, and error counts. Build requires linking this file with `imdrover.c`, `imath.c`, `imrat.c`, and `iprime.c`.
