# Research: sources/valgrind/memcheck/tests/vbit-test/irops.c

## Purpose
This file is the vbit-test registry for VEX primitive operations. It maps each `IROp` to a printable name, an expected undefinedness propagation class, and per-architecture enable flags so the test harness only attempts operations that are supported by the current backend.

## Important APIs/Data Structures
The central data structure is the static `irop_t irops[]` table, populated with `DEFOP(op, ukind)` and architecture bitfields. `get_irop(IROp op)` is the exported lookup API. The file also uses `STATIC_ASSERT` to require table coverage for the full `Iop_INVALID + 1` through `Iop_LAST - 1` enum range.

## Control Flow
`get_irop` linearly scans the table, finds the descriptor with a matching opcode, applies architecture-specific compile-time branches, and either returns the descriptor or `NULL` if the op is unsupported on this host. Unknown opcodes print an error and exit.

## Dependencies
It depends on `pub_tool_basics.h` for `STATIC_ASSERT`, `vtest.h` for `irop_t`, `IROp`, and `panic`, plus platform macros such as `__x86_64__`, `__powerpc__`, `__mips__`, `__arm__`, and `__i386__`.

## Integration Points
`main.c` calls `get_irop` while iterating all VEX ops. The returned `undef_kind`, immediate metadata, and architecture flags drive test construction and expected V-bit propagation.

## Risks
The table must stay synchronized with VEX `IROp`; the compile-time assertion catches size drift but not wrong ordering, wrong propagation class, or stale architecture flags. Power runtime feature checks call helper programs and can skip coverage if helper return-code interpretation changes.

## Test/Build Signals
Successful compilation proves table cardinality matches `Iop_LAST`. Runtime signals include skipped `UNDEF_UNKNOWN` ops, architecture-dependent `NULL` returns, and failure reports from downstream vbit comparisons.
