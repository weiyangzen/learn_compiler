# Research: sources/uclibc-ng/ldso/include/tlsdeschtab.h

## Purpose
Implements the shared-build hash table support for dynamic TLS descriptor arguments.

## Important APIs/Data Structures
Defines helper functions `hash_tlsdesc`, `eq_tlsdesc`, `map_generation`, `and _dl_make_tlsdesc_dynamic. It uses struct tlsdesc_dynamic_arg`, `struct funcdesc_ht`, and TLS slotinfo structures.

## Control Flow
For shared builds, `_dl_make_tlsdesc_dynamic` creates or reuses a per-map descriptor hash table, searches by TLS offset, allocates a `tlsdesc_dynamic_arg` when absent, records a generation count derived from slotinfo state, and returns the argument pointer.

## Dependencies
Depends on `inline-hashtab.h`, `_dl_malloc`, `_dl_exit`, `struct link_map`, `GL(dl_tls_dtv_slotinfo_list)`, `and GL(dl_tls_generation). It is active only under SHARED`.

## Integration Points
AArch64 TLS descriptor relocation uses this helper when static TLS cannot be allocated and the descriptor must call a dynamic resolver path.

## Risks
Allocation failure after slot insertion is not checked for the final `_dl_malloc`, so low-memory behavior is risky. Generation calculations assume slotinfo list consistency and correct module IDs.

## Test/Build Signals
Runtime tests should load TLS-using shared libraries dynamically on TLS descriptor architectures, especially after threads exist and static TLS fallback is unavailable.
