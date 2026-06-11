# Research: sources/lttng-tools/src/common/consumer/consumer-type.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-type.hpp`
- Purpose: defines the consumer-type enum and a `fmt` formatter specialization for readable logging.
- Important symbols/configuration: `enum lttng_consumer_type` includes `UNKNOWN`, `KERNEL`, `64_UST`, and `32_UST`; `fmt::formatter<lttng_consumer_type>` maps enum values to human-readable strings.
- Dependencies: `<common/format.hpp>` and `fmt`; includes a comment about an old GCC bug requiring the specialization to live in namespace `fmt`.
- Integration role: standardizes how consumer type is represented in typed code and in formatted diagnostics.
- Risks: `default: std::abort()` makes unknown enum values fail hard rather than degrade gracefully, which is intentional but strict.
- Study notes: tiny file, but it is an example of the codebase’s pattern of attaching `fmt` formatters close to type definitions.
