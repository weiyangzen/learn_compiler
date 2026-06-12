# Research: sources/valgrind/coregrind/m_replacemalloc/replacemalloc_core.c

## Purpose

`replacemalloc_core.c` provides the core side of Valgrind's malloc replacement support. It defines replacement-malloc command-line options, exposes the effective client redzone size, and routes client malloc/free/realloc operations to the client arena implemented in `m_mallocfree.c`.

## Important APIs/data structures

- `VG_(clo_trace_malloc)` controls tracing of replacement malloc activity.
- `VG_(clo_realloc_zero_bytes_frees)` defaults to `True` on Linux non-musl and `False` elsewhere.
- `VG_(clo_alignment)` sets minimum default alignment and starts at `VG_MIN_MALLOC_SZB`.
- `VG_(replacement_malloc_process_cmd_line_option)` parses replacement-malloc-related options.
- `VG_(malloc_effective_client_redzone_size)` returns the client arena's effective redzone size and asserts malloc replacement is enabled.
- `VG_(cli_malloc)`, `VG_(cli_realloc)`, `VG_(cli_free)`, and `VG_(cli_malloc_usable_size)` are client allocation service wrappers.
- `VG_(addr_is_in_block)` checks whether an address falls inside a block including redzones.

## Control flow

Option processing accepts `--alignment`, validates it as a power of two in `VG_MIN_MALLOC_SZB..4096`, and handles xtree-memory, xtree output file, xtree compression, trace-malloc, and realloc-zero-size behavior options. Unknown arguments return `False` so another parser can try them.

Client allocation dispatch is thin. `VG_(cli_malloc)` selects `VG_(arena_malloc)` when requested alignment equals the minimum malloc alignment; otherwise it calls `VG_(arena_memalign)`. `VG_(cli_realloc)`, `VG_(cli_free)`, and `VG_(cli_malloc_usable_size)` directly call client-arena functions with fixed cost-centre labels. The redzone query delegates to `VG_(arena_redzone_size)(VG_AR_CLIENT)` after checking `VG_(needs).malloc_replacement`.

## Dependencies

The file depends on core basics, libc string helpers, printing, assertions, tool interface state (`VG_(needs)`), arena allocation APIs, option globals/macros, and public replacement-malloc declarations. It relies on option globals for xtree memory settings declared in `m_options.c`.

## Integration points

- Replacement malloc wrappers in preload/tool code use the `VG_(cli_*)` functions to allocate client memory under Valgrind control.
- `m_mallocfree.c` supplies the client arena, redzone size, alignment handling, and usable-size logic.
- Tool configuration through `VG_(needs).malloc_replacement` must be active before redzone-size queries.
- XTree memory options parsed here feed the broader memory profiling/reporting subsystem through shared `VG_(clo_xtree_*)` globals.

## Risks

- Alignment validation happens during option parsing, but `VG_(cli_malloc)` still relies on `VG_(arena_memalign)` to abort on invalid direct callers.
- `VG_(addr_is_in_block)` subtracts `rz_szB` from `start`; callers must pass sensible block starts to avoid unsigned underflow surprises in low-address edge cases.
- Platform-dependent default for zero-size realloc must match expected libc behavior.
- Thin wrappers mean client arena initialization timing and tool redzone configuration are inherited risks from `m_mallocfree.c`.

## Test/build signals

Tests should cover option parsing success/failure for `--alignment`, xtree options, trace-malloc and realloc-zero-size flags, malloc dispatch for minimum and larger alignments, realloc/free/usable-size delegation, effective redzone query after malloc replacement setup, and `addr_is_in_block` behavior for payload and redzone addresses. Build coverage should include Linux musl/non-musl and non-Linux defaults for `VG_(clo_realloc_zero_bytes_frees)`.
