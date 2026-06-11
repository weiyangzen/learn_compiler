# Research: sources/systemtap/runtime/linux/addr-map.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/linux/addr-map.c`
Kernel backend for bad-address validation, with a fast path when `PR12970` is not enabled and a more elaborate blockmap implementation otherwise. Important symbols are `lookup_bad_addr[_user]`, `stp_access_ok`, `stp_nmi_uaccess_okay`, privilege checks, and optional map helpers like `add_bad_addr_entry`. It is central safety infrastructure for generated dereference operations; risks are privilege/context correctness, kernel API/version variability, and the unfinished blockmap maintenance path (`delete_bad_addr_entry` empty).
