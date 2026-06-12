# Research: sources/valgrind/VEX/priv/main_util.c

## Purpose
`main_util.c` implements VEX's private utility layer: temporary/permanent arena allocation, assertion/panic/fatal reporting, minimal printf/sprintf support, string/zeroing helpers, exported allocation statistics, and little-endian misaligned memory access helpers.

## Important APIs/Data Structures
- Allocation arenas are `temporary[N_TEMPORARY_BYTES]` and `permanent[N_PERMANENT_BYTES]`, selected through `VexAllocMode`.
- `private_LibVEX_alloc_first`, `private_LibVEX_alloc_curr`, and `private_LibVEX_alloc_last` are the fast-path allocation pointers used by `LibVEX_Alloc_inline`.
- Allocation APIs include `vexSetAllocMode`, `vexGetAllocMode`, `vexAllocSanityCheck`, `vexSetAllocModeTEMP_and_clear`, `LibVEX_ShowAllocStats`, and `LibVEX_Alloc`.
- Error/logging APIs include `vex_assert_fail`, `vpanic`, `vfatal`, `vex_printf`, `vex_sprintf`, and `vex_vsprintf`.
- Utility APIs include `vex_strlen`, `vex_streq`, `vex_bzero`, `read_misaligned_UInt_LE`, `read_misaligned_ULong_LE`, `write_misaligned_UInt_LE`, and `write_misaligned_ULong_LE`.

## Control Flow
Allocation mode switches first save the current arena cursor, verify sanity, then point the fast allocation globals at the requested arena. `vexSetAllocModeTEMP_and_clear` accumulates temporary allocation totals, resets the temporary cursor, optionally refreshes Valgrind inner mempools, and revalidates invariants. Out-of-memory reporting prints arena bounds and calls `vpanic`.

Formatting flows through `vprintf_wrk`, which parses a small printf subset and emits characters to a sink. `vex_printf` uses a buffered sink that flushes to `vex_log_bytes`; `vex_sprintf` uses a buffer sink and asserts the returned length. Assertion, panic, and fatal paths print diagnostics and call `vex_failure_exit`.

## Dependencies
The file depends on `libvex_basictypes.h`, `libvex.h`, `main_globals.h`, and `main_util.h`. Inner-client configurations additionally rely on Valgrind mempool request macros exposed through `main_util.h`.

## Integration Points
All VEX translation phases depend on the arena allocator for temporary IR and instruction objects. `main_main.c` clears the temporary arena per translation. Architecture code uses `vex_printf` for trace output, `vassert` for invariants, and the misaligned access helpers when decoding or emitting byte streams.

## Risks
The allocator is a fixed-size global arena and is not reentrant or thread-safe. Permanent storage is intentionally small, so accidental permanent allocation can exhaust it. The printf implementation is deliberately incomplete and only supports a limited set of specifiers; using unsupported format features prints them literally or asserts. The sprintf path has no explicit destination length parameter. Misaligned helpers are little-endian only.

## Test/Build Signals
Useful signals include arena sanity assertions across allocation mode changes, tests that translate blocks repeatedly without temporary arena growth, expected OOM diagnostics under forced small arena sizes, format-string smoke tests for supported specifiers, and byte-accurate tests for little-endian misaligned reads/writes. Build signals include `ENABLE_INNER` builds exercising mempool request paths.
