# Research: sources/systemtap/runtime/addr-map.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/addr-map.h`
Declares `lookup_bad_addr` and normalizes backend-specific types like `stp_mm_segment_t`, `VERIFY_READ`, and `VERIFY_WRITE`. It bridges translator/runtime code to backend address-safety checks; risk is ABI/config sensitivity around `set_fs` era differences and platform typedef selection.
