# Research: sources/mold/third-party/zlib/examples/enough.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/enough.c`

Purpose: offline analysis tool that enumerates valid complete prefix codes under a length limit and computes worst-case inflate Huffman table usage.

Important symbols/configuration:
- Global `g` stores max length, root bits, memoization arrays, visited-state tables, current code histogram, and output accumulation.
- `map()` packs `(syms, left, len)` into indices for `g.num` and `g.done`.
- `count()` recursively counts reachable prefix-code states with memoization.
- `been_here()` tracks `(syms,left,len,mem,rem)` search states using dynamically growing bit-vectors.
- `examine()` computes inflate table memory for subcodes; `enough()` scans reachable nodes starting at `root + 1`.
- `string_t` is a small growable string helper for reporting maximizing subcodes.

Dependencies:
- Standard C library only.
- Conceptually coupled to zlib inflate table construction rules, but does not call zlib APIs.

Integration role:
- Research/support tooling for choosing or validating inflate table bounds, not runtime library code.
- Useful for understanding why inflate table sizing constants are safe.

Risks:
- Recursive state-space exploration can consume large memory/time for larger inputs.
- Overflow is guarded with assertions and explicit checks, but behavior depends on `uintmax_t` capacity.
- `string_printf()` reuses a `va_list` after `vsnprintf()` and potential reallocation without `va_copy`/restart; that is fragile/non-portable.

Study notes:
- The explanatory comments are the main value: they explain the `(syms,left,len)` state model and how inflate’s two-level tables drive memory usage.
- Trace `count()` first, then `examine()` for the memory side.
