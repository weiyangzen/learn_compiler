# Research: sources/systemtap/runtime/stp_string.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stp_string.h`
Small companion header with octal/hex digit macros and the `_stp_text_str` prototype. Integration role is exposing the escaping routine to the rest of runtime code. Risk is negligible; study note is that implementation details like UTF-8 decoding live entirely in the `.c`.
