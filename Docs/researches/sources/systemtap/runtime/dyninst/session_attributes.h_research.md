# Research: sources/systemtap/runtime/dyninst/session_attributes.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/session_attributes.h`
Declares `_stp_session_attributes` layout and the init/setter helpers. It is ABI-relevant because these fields are shared across processes through the dyninst session block.
