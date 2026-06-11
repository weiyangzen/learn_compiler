# Research: sources/systemtap/runtime/dyninst/runtime_defines.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/runtime_defines.h`
Sets compile-time dyninst runtime knobs like `_GNU_SOURCE`, `_FILE_OFFSET_BITS`, disabling overload logic, pagefault stubs, and a local `bool` definition. It is low-level portability/config plumbing; risk is namespace collisions from custom `bool`.
