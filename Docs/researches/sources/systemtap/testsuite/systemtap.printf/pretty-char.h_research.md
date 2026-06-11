# Research: sources/systemtap/testsuite/systemtap.printf/pretty-char.h

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.printf/pretty-char.h`
Tiny header defining `struct pretty_chars { char a, b, c, d, e; };`. It exists as simple pretty-printer input for contiguous scalar fields. Risk is low; study it as the control case against more complex layouts like bitfields or padded structs.
