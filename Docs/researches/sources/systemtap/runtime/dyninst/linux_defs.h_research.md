# Research: sources/systemtap/runtime/dyninst/linux_defs.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/linux_defs.h`
User-space reimplementations of many kernel macros/types/helpers: min/max/clamp, atomics, `do_div`, `strlcpy/strlcat`, `__get_user`/`__put_user`, and related annotations. It is foundational compatibility glue for sharing runtime code between kernel and dyninst backends. Risks are semantic drift from kernel behavior, macro side-effect pitfalls, and hidden dependence on `__copy_from_user/__copy_to_user` correctness.
