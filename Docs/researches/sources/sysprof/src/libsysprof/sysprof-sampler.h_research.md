# Research: sources/sysprof/src/libsysprof/sysprof-sampler.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-sampler.h`
Purpose: public constructor/type macros for the sampler instrument. Important symbols: `sysprof_sampler_new()`. Dependencies: `sysprof-instrument.h`. Integration: straightforward opt-in to perf sampling. Study note: no public configuration knobs are visible here; sampling policy lives in the implementation.
