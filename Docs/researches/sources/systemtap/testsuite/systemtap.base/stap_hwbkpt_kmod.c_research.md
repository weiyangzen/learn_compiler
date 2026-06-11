# Research: sources/systemtap/testsuite/systemtap.base/stap_hwbkpt_kmod.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/stap_hwbkpt_kmod.c`
- Purpose/integration: kernel module exposing writable/readable `/proc/stap_hwbkpt_cmd` and a global watched integer `stap_hwbkpt_data`; user writes change the memory location so SystemTap can attach hardware data breakpoints.
- Key points/risks/study: version guard selects `file_operations` vs `proc_ops`; depends on procfs and uaccess helpers; `stm_read_cmd()` does pointer arithmetic on `&stap_hwbkpt_data + *fpos`, which is type-scaled rather than byte-scaled, so nonzero offsets would be suspicious.
