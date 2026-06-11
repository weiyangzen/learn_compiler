# Research: sources/perfetto/include/perfetto/ext/base/murmur_hash.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/murmur_hash.h`
Purpose: main modern hashing layer using MurmurHash64A and an Abseil-style combiner API. Important symbols: `murmur_internal::MurmurHashMix`, `MurmurHashBytes`, float normalization helpers, `MurmurHashCombiner`, `MurmurHashCombine`, `MurmurHashValue`, and `MurmurHash<T>` with heterogeneous lookup support. Dependencies/integration: plugs into `PerfettoHashValue` from `hash.h`, supports built-ins, strings, enums, floats, and explicitly forbids pointer arguments in `Combine()` to catch misuse. Risks/study: it is a combiner, not a true streaming hash; float canonicalization handles `-0.0` and NaNs, and custom types must supply `PerfettoHashValue` or compilation fails.
