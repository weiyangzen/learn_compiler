# Research: sources/systemtap/runtime/linux/syscalls-common.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/syscalls-common.h`
- Shared declarations for syscall value-to-string lookup helpers.
- Defines `_stp_val_array { long val; char *name; }` and macro `V(a)` for building constant lookup tables.
- Declares `_stp_lookup_str2`, `_stp_lookup_str`, `_stp_lookup_or_str2`, `_stp_lookup_or_str` but does not define them here.
- Integration role: common interface for syscall decoders and pretty-printers elsewhere in the runtime.
- Study note: header is interface-only; actual matching/base-format behavior is outside the provided snippet.
