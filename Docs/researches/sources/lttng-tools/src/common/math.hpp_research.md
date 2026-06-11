# Research: sources/lttng-tools/src/common/math.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/math.hpp`
- Purpose: tiny numeric helper namespace, currently only testing whether an integral value is a power of two.
- Important symbols: `lttng::math::is_power_of_two(IntegralType value)`.
- Dependencies/integration: uses `std::is_integral` and `__builtin_popcount`; useful for validating ring-buffer/channel settings such as subbuffer counts.
- Risks/study notes: `__builtin_popcount` operates on `unsigned int`, so this implementation is only obviously correct for types fitting that width; larger integral types would need `popcountll`-style handling.
