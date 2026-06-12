# Research: sources/valgrind/VEX/TODO.txt

## Purpose
`TODO.txt` is an old VEX maintenance note listing correctness, optimization, JIT-speed, and integration tasks. It records design concerns and deferred work rather than participating in the build.

## Important APIs/Data Structures
- The document is grouped into `Critical (correctness)`, `Optimisation opportunities`, `JIT speedups`, and `Integration`.
- Correctness topics include x86 instruction selection around helper calls, precise exceptions in IR optimization, and x86 floating-point accuracy.
- Optimization topics include better instruction selection for Memcheck artifacts, translation-table miss-rate assessment, stack-update pass improvements, profiling, bit-expression CSE policy, and x86 RMI memory cases.
- Integration topics include removing `sloppy-malloc` and `partial-loads-ok`, clarifying instrumentation optimization order, restricting dirty helpers from writing SP/IP, documenting IR semantics, adding IR utilities, and generic stack-pointer identification.

## Control Flow
There is no executable control flow. The file is a static list last updated on 15 Nov 2004.

## Dependencies
The notes refer conceptually to VEX subsystems: instruction selection, IR optimizer, x86 guest translation, Memcheck instrumentation artifacts, dirty helpers, stack-pointer handling, and profiling infrastructure. It has no direct file or build dependencies.

## Integration Points
The file integrates as developer guidance for VEX and Valgrind maintainers. Items correspond to code areas in VEX backends, optimizer passes, helper-call conventions, and Valgrind instrumentation behavior.

## Risks
- The file is very old, so tasks may be obsolete, completed elsewhere, or inconsistent with current architecture support.
- Because it is not mechanically linked to issues or tests, it can mislead readers if treated as an authoritative current roadmap.
- Some listed items, such as helper SP/IP side effects and precise exceptions, are correctness-sensitive and need tests before changes.

## Test/Build Signals
There are no direct build signals. Acting on any item should be validated through VEX unit/regression tests, Valgrind full `make check`/`regtest`, architecture-specific translation tests, and Memcheck-definedness behavior where applicable.
