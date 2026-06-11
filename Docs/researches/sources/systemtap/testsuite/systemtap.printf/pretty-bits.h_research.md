# Research: sources/systemtap/testsuite/systemtap.printf/pretty-bits.h

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.printf/pretty-bits.h`
Defines `struct pretty_bits` with signed/unsigned 4-bit bitfields over `char` and `int`. Purpose is ABI-sensitive pretty-print coverage for bitfield decoding and sign-extension. Study notes: layout, packing, and signedness are compiler/ABI sensitive, so this header is mainly valuable as probe data shape, not portable application logic.
