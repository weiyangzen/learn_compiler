# Research: sources/perfetto/src/profiling/memory/sampler.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/sampler.h`
- Purpose: implements a Poisson-style allocation sampler that converts raw allocations into sampled attribution sizes.
- Important symbols/config: `kSamplerSeed`, `Sampler::{SetSamplingInterval,SampleSize,NextSampleInterval,NumberOfSamples}`, fields `sampling_interval_`, `sampling_rate_`, `interval_to_next_sample_`.
- Dependencies/integration: uses exponential distribution over the shared RNG; intended for heap profiling clients deciding whether to emit allocation records.
- Risks/study notes: explicitly not thread-safe; `SampleSize` returns full allocation size for allocations at least as large as the interval; comments note exponential is an approximation to geometric sampling.
