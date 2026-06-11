# Research: sources/perfetto/src/tracing/core/patch_list.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/patch_list.h`
- Purpose: stable-address container for deferred proto size-field patches when nested messages span shared-memory chunks.
- Important symbols: `Patch` (`chunk_id`, `offset`, `size_field`, `is_patched()`); `PatchList` using `std::forward_list` plus `last_` iterator to emulate push-back.
- Dependencies: shared-memory ABI constants/types, logging.
- Integration role: supports out-of-band patch metadata needed by chunked trace packet serialization.
- Risks: pointer stability is the core requirement, which is why vector-like containers are avoided; comments note move-constructor concerns elsewhere in the codebase.
