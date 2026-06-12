# Research: sources/valgrind/coregrind/pub_core_transtab_asm.h

## Purpose
This assembly-facing header defines constants and offsets for Valgrind's fast translation-table lookup cache. It keeps handwritten dispatch assembly synchronized with the C `FastCacheSet` layout and hash-cache dimensions.

## Important APIs/Data Structures
- `VG_TT_FAST_BITS` is 13, giving `VG_TT_FAST_SETS` equal to 8192 sets.
- `VG_TT_FAST_MASK` masks computed hash values to the set range.
- `VG_FAST_CACHE_SET_BITS` is the log2 size of a `FastCacheSet`: 6 for 64-bit host layouts and 5 for 32-bit layouts.
- `FCS_g0`, `FCS_h0`, `FCS_g1`, `FCS_h1`, `FCS_g2`, `FCS_h2`, `FCS_g3`, and `FCS_h3` are byte offsets for guest/host entries in each set.

## Control Flow
Dispatch assembly uses these constants to compute a set index from a guest address, scale into `VG_(tt_fast)`, compare guest entries, and branch to matching host code. Cache updates are done elsewhere, but the assembly relies on the documented four-way MRU/LRU convention.

## Dependencies
This file intentionally avoids C types and includes because it is used by assembly. Its macros must match `FastCacheSet` in `pub_core_transtab.h` and dispatch assembly labels such as `VG_(disp_cp_xindir)`.

## Integration Points
The file is included by `pub_core_transtab.h` and target dispatch assembly. It is a contract among C cache-management code, C administrative lookup, and performance-critical indirect-branch dispatch.

## Risks
Any mismatch between these offsets and the C struct corrupts fast-cache lookups. Adding a new architecture requires choosing the correct 32-bit or 64-bit layout bucket. Hash comments document architecture-specific instruction alignment; if dispatch assembly diverges from C hash logic, indirect branches may miss cache entries unexpectedly.

## Test/Build Signals
Assembly builds fail if a target lacks a macro branch. Runtime signals include indirect-branch correctness and performance. The C `STATIC_ASSERT`s in `pub_core_transtab.h` provide partial verification that layout and address widths are as expected.
