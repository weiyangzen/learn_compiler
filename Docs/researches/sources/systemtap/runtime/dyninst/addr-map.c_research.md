# Research: sources/systemtap/runtime/dyninst/addr-map.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/addr-map.c`
Dyninst address-check stub: `lookup_bad_addr` always returns `0`, effectively allowing accesses. It satisfies the common API but does not enforce protection; major risk is that dyninst mode relies on other mechanisms for memory-safety and could mask bad-address bugs.
