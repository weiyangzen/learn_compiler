# Research: sources/nasm/disasm/sync.c

## Purpose
`sync.c` maintains synchronization points for ndisasm. Sync points tell the disassembler where to restart decoding or which byte ranges to skip, supporting user-provided sync/skip options and autosync from decoded relative branch targets.

## Important APIs/Data Structures
- `init_sync()` allocates the sync heap.
- `add_sync(uint64_t pos, uint64_t length)` inserts a sync point with optional skip length.
- `next_sync(uint64_t position, uint64_t *length)` returns the next live sync point at or after the current position.
- Internal `struct Sync { uint64_t pos; uint64_t length; }` entries are stored in a 1-based binary min-heap.

## Control Flow
Initialization allocates an initial heap. `add_sync()` grows the heap when needed, appends the new point, and bubbles it upward by position. If growth fails once, future growth attempts are suppressed. `next_sync()` removes expired entries whose range ends before or at the requested position, restores heap order downward, then returns the smallest remaining position and its length or zero when none exists.

## Dependencies
It includes `compiler.h`, `nasmlib.h`, and `sync.h`. Allocation uses NASM memory wrappers for initial allocation and raw `realloc()` for growth.

## Integration Points
`ndisasm.c` initializes the heap, adds user `-s` and `-k` entries, queries `next_sync()` while reading/decoding, and skips ranges when a sync point has nonzero length. `disasm.c` calls `add_sync()` for autosync branch targets.

## Risks
Out-of-memory during heap growth silently drops new sync points after setting a sticky failure flag. Returning zero for "no sync" collides with a real sync at address zero, so callers check both position and length. Heap ordering is by position only; overlapping regions need caller-side interpretation.

## Test/Build Signals
Unit tests should insert points out of order, verify monotonic `next_sync()` results, verify expiration of completed skip ranges, cover growth beyond the initial chunk, and exercise position zero and overlapping ranges.
