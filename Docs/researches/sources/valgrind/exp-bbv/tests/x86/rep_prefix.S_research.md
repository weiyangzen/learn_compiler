# Research: sources/valgrind/exp-bbv/tests/x86/rep_prefix.S

## Purpose
x86 assembly regression test ensuring exp-bbv treats `rep`, `repe`/`repz`, and `repne`/`repnz` string-instruction prefixes as single instruction executions despite many memory iterations.

## Important APIs/Data Structures
Exports `_start` and uses `buffer1`/`buffer2` as string operation areas. Registers `%ecx`, `%esi`, `%edi`, `%eax`, and flags drive repeated load/store/move/compare/scan cases. Some prefix order tests are encoded with `.byte`.

## Control Flow
The program clears direction, tests both size-prefix/rep-prefix orderings, performs repeated stores and loads at byte/word/dword widths, moves data between buffers, compares equal and unequal regions with `repe` and `repne`, scans for equal and non-equal values, prints an error on failed semantic checks, and exits via OS-specific syscall logic.

## Dependencies
Depends on x86 string instruction semantics, assembler preprocessing for OS exit paths, and freestanding 32-bit linkage.

## Integration Points
Built by the x86 exp-bbv makefile and checked by `rep_prefix.vgtest` against expected stderr.

## Risks
Instrumentation that expands repeated string operations into per-iteration BBV events will fail this test. Prefix byte-order handling must account for assembler-version differences.

## Test/Build Signals
Passing behavior is no semantic error output and stable exp-bbv output showing repeated string instructions counted as intended.
