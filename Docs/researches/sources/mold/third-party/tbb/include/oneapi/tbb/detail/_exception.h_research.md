# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_exception.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_exception.h`
- Purpose: declares TBB exception IDs, exported exception classes, and a centralized throw helper.
- Important symbols: `exception_id` enum includes container-relevant values such as `bad_last_alloc`, `out_of_range`, `reservation_length_error`, and `invalid_load_factor`. Exported classes: `bad_last_alloc`, `user_abort`, `missing_wait`, `unsafe_wait`. `r1::throw_exception(exception_id)` centralizes throwing.
- Dependencies: `_config.h`, `<new>`, `<exception>`, `<stdexcept>`.
- Integration role: internal code uses lightweight IDs instead of throwing concrete exceptions inline, reducing template bloat and decoupling headers from throwing codegen.
- Risks: actual mapping from `exception_id` to thrown type/message is outside this file; readers need implementation sources for exact runtime behavior.
- Study notes: when container code calls `throw_exception(exception_id::...)`, this header defines the contract but not the implementation.
