# Research: sources/lttng-ust/src/common/dynamic-type.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/dynamic-type.c`
Purpose: runtime metadata for LTTng “dynamic type” tagged values. It builds an enum descriptor and a parallel array of event-field descriptors for each supported dynamic type, then exposes lookup functions for the variant field list and the tag field. Integration role is schema/trace-metadata generation for dynamically typed fields. Risk: the enum ordering is ABI/schema significant because lookup is direct by numeric tag.
