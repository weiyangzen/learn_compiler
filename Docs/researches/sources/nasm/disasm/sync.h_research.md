# Research: sources/nasm/disasm/sync.h

## Purpose
`sync.h` declares the small synchronization-point API used by ndisasm and the decoder autosync path.

## Important APIs/Data Structures
- `init_sync()` prepares internal storage.
- `add_sync(uint64_t position, uint64_t length)` registers a restart or skip point.
- `next_sync(uint64_t position, uint64_t *length)` queries the next pending point and optionally returns its skip length.

## Control Flow
The header has no implementation flow. Its expected lifecycle is initialize once, add points before or during decoding, and query repeatedly as the input offset advances.

## Dependencies
It relies on fixed-width integer types being available through prior common NASM includes; implementation includes `compiler.h`.

## Integration Points
Used by `ndisasm.c` for CLI `-s`/`-k` and by `disasm.c` when autosync adds relative branch targets.

## Risks
The API has global internal state and is not reentrant or per-disassembler-instance. A zero return value is also the no-sync sentinel, so callers need the paired length check pattern used by `ndisasm.c`.

## Test/Build Signals
Compilation validates declarations against `sync.c`. Behavior is best tested through ndisasm sync options and focused heap-order tests.
