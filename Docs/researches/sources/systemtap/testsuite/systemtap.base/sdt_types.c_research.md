# Research: sources/systemtap/testsuite/systemtap.base/sdt_types.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt_types.c`
- Purpose/integration: broad SDT type-coverage corpus; `main` declares signed/unsigned scalars, qualified pointers, arrays, bitfields, enums, incomplete types, floats, and constants, then emits probes to verify type decoding and argument materialization.
- Key points/risks/study: major config gates are `NO_LONG_LONG`, `STAP_SDT_V1`, C++/GCC feature checks, and `__SIZEOF_SIZE_T__ == 8`; depends on `sys/sdt.h`, libc `sscanf`, and compiler layout rules; this file is intentionally ABI-sensitive, especially around bitfields, qualifiers, array decay via `ARRAY(x)`, float handling, and the encoded probe name `something__dash__dash__something`.
