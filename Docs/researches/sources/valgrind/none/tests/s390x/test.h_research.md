# Research: sources/valgrind/none/tests/s390x/test.h

## Purpose
Provides convenience helpers for small standalone s390x tests, especially direct syscall output/exit helpers and condition-code extraction without using `ipm`.

## Important APIs/Data Structures
Macros include `EXIT`, `SAY`, `TEST`, and `BRASLCLOBBER`. Function `say()` writes via `svc3`. `get_cc()` decodes CC using `brc` masks. `dump_field()` prints bytes as hex, and `mysleep()` wraps `select` through `svc5`.

## Control Flow
The header defines inline utilities only. Consumers call `SAY`, `EXIT`, `get_cc`, or dumping/sleep helpers from their own `main()` routines.

## Dependencies
Includes `<stdio.h>`, `<sys/time.h>`, and local `svc.h`. Requires s390x inline assembly and Linux syscall numbers.

## Integration Points
Used by multiple s390x tests that need minimal libc interaction or CC inspection, including string and logical memory-operation tests.

## Risks
Functions are defined in the header, so it is safest in one translation unit per test. `get_cc()` depends on branch behavior, and syscall wrappers bypass libc portability.

## Test/Build Signals
Build signals are from consumers. Passing consumers rely on stable hex dump formatting and syscall-based output.
