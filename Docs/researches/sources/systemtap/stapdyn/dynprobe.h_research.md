# Research: sources/systemtap/stapdyn/dynprobe.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/dynprobe.h`
- Defines the small ABI-facing data model for discovered probes.
- `dynprobe_location` stores module probe index, code offset, semaphore offset, flags, and precomputed `return_p`.
- `dynprobe_target` groups probe locations by resolved target path; empty path is later used for non-object/global process probes.
- Declares `find_dynprobes()` as the main discovery entrypoint used by the mutator.
- Dependencies are minimal: C integer types plus C++ `string`/`vector`.
- Study note: this header is central because both mutator-side orchestration and mutatee-side injection pass around these structs rather than raw module callbacks.
