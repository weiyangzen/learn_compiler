# Research: sources/llvm-project/openmp/libompd/test/api_tests/test_ompd_get_curr_parallel_handle.c

## Purpose
This API test targets `ompd_get_curr_parallel_handle`, inferred from the listed source filename and its lit RUN lines. It compiles a small OpenMP program, stops it under the libompd-enabled GDB plugin, and validates getter output for runtime/debugger state with FileCheck.

## Important APIs/Data Structures
- Primary OMPD API under test, inferred from the listed source filename: `ompd_get_curr_parallel_handle`.
- Test entry points/functions visible in the C source: `main`.
- Included headers: `omp.h, stdio.h`.

## Control Flow
The lit `RUN` lines compile with `%gdb-compile` and execute GDB through `%gdb-test`. The listed `RUN` lines delegate debugger commands through `%s.cmd` or related substitutions, then validate the debugger-side API test flow for `ompd_get_curr_parallel_handle`. The C program supplies the OpenMP runtime state at the breakpoint, often by entering a parallel/task region or calling the shared test helper.

## Dependencies
The test depends on `lit.cfg` substitutions, the libompd GDB Python plugin, FileCheck, an OpenMP-capable C compiler, generated `omp-tools.h`, and the shared OMPT test plugin/harness when the source includes `ompt_plugin.h`. Its behavior also depends on debug info (`-g -gdwarf-4`) being readable by the plugin.

## Integration Points
This file is part of `libompd/test/api_tests` and validates the public debugger API boundary rather than internal C++ helpers directly. It integrates with `.cmd` scripts next to the source and with libompd runtime implementations in `libompd/src`.

## Risks
The test is sensitive to breakpoint line numbers, GDB availability, Python plugin loading, OpenMP runtime scheduling, and exact FileCheck output text. If runtime structure layouts change without plugin updates, API calls can fail even though the C test still compiles.

## Test/Build Signals
RUN directives: `RUN: %gdb-compile 2>&1 | tee %t.compile`, `RUN: %gdb-test -x %s.cmd %t 2>&1 | tee %t.out \`, `RUN:                                    | FileCheck -check-prefix=CMD %s`, `RUN: %gdb-test -x %s.cmd2 %t 2>&1 | tee %t.out2 | FileCheck %s`.
FileCheck expectations include: `: Return code is stale_handle`.
