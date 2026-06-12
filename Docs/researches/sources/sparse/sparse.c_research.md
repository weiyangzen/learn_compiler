# Research: sources/sparse/sparse.c

## Purpose
`sparse.c` is the main Sparse checker client. It parses, expands, linearizes, and checks symbols for warnings such as context imbalance, suspicious casts, value ranges, large memory-copy counts, and compound type layout information.

## Important APIs/Data Structures
Important internal routines include `check_context()`, `check_instructions()`, `check_one_instruction()`, `check_call_instruction()`, and `check_symbols()`. It inspects `struct entrypoint`, `struct basic_block`, `struct instruction`, `struct context`, and symbol lists. `struct checkfn` maps selected builtin-like function identifiers to call checkers.

## Control Flow
`main()` disables normal output, calls `sparse_initialize()`, checks the initial symbol list, then checks each parsed file. `check_symbols()` expands each symbol, linearizes it, optionally prints the entrypoint, then checks instruction and context behavior. Context checking recursively walks basic blocks from entry, accumulating `OP_CONTEXT` increments and comparing against required entry/exit counts.

## Dependencies
The file depends on Sparse parsing, symbol, expression, and linearization APIs. It uses global warning flags such as `Wcontext`, `Wuninitialized`, `Wmemcpy_max_count`, `dbg_entry`, `dbg_compound`, and `die_if_error`.

## Integration Points
This is the normal command-line analysis frontend. It integrates with the linearizer for IR-level checks and with diagnostics for warnings and informational compound-size reports.

## Risks
Context traversal caches one context value per basic block, so paths with different lock counts warn. The memcpy-size checker only handles literal byte counts and does not perform range analysis. Cast warnings are gated by `verbose`, which affects diagnostic coverage.

## Test/Build Signals
Useful tests include functions with lock/unlock context annotations, casts that drop bits or change sign, `memset`/`memcpy` calls with large constant counts, uninitialized entry needs, and `-Wcompound`-style layout reporting.
