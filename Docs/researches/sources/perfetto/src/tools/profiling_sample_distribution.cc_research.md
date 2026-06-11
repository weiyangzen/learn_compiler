# Research: sources/perfetto/src/tools/profiling_sample_distribution.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/profiling_sample_distribution.cc`
Purpose: stdin-driven simulator for heap sampling distributions, replaying `(callsite,size)` pairs through `Sampler` and printing totals per iteration. Important CLI/config symbols are `-i` sampling interval, `-t` times, `-s` seed, and the `Sampler::SampleSize` loop; integration role is offline analysis of expected sampled allocation distributions; risks/study notes: `init_seed` is parsed but unused in the visible code, and iteration numbers print in descending countdown order.
