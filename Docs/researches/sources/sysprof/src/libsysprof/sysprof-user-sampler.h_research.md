# Research: sources/sysprof/src/libsysprof/sysprof-user-sampler.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-user-sampler.h`
- Public opaque instrument type for the user sampler with `sysprof_user_sampler_new(guint stack_size)`.
- ABI note: feature is marked `SYSPROF_AVAILABLE_IN_48`.
- Study note: constructor preconditions are strict in the implementation: positive stack size and page-size alignment.
