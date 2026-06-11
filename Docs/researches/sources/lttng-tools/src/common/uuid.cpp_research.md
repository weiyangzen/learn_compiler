# Research: sources/lttng-tools/src/common/uuid.cpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/uuid.cpp`
- Purpose: UUID conversion, parsing, nil-checking, and RFC4122 version-4 generation.
- Important symbols: `lttng_uuid_to_str()`, `lttng::utils::uuid_to_str()`, `lttng_uuid_from_str()`, `lttng_uuid_is_nil()`, and `lttng_uuid_generate()`.
- Dependencies: string helpers, error/logging, formatting, and `lttng::random::produce_best_effort_random_seed()` for one-time seeding.
- Integration role: shared UUID utility for converting between binary `lttng_uuid` and text forms and for generating identifiers used elsewhere in the project.
- Risks: generation uses `rand()`/`srand()` after a one-time seed, which is weaker and more stateful than a dedicated CSPRNG; initialization flag `lttng_uuid_is_init` is not synchronized, so concurrent first use is a thread-safety concern.
- Study notes: the version/variant bits are explicitly patched after random byte generation. Parsing validates exact string length before `sscanf`.
