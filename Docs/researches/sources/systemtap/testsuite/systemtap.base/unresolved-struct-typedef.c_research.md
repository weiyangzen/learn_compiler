# Research: sources/systemtap/testsuite/systemtap.base/unresolved-struct-typedef.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/unresolved-struct-typedef.c`
- Purpose/integration: regression test for DWARF type resolution through `typedef struct tm tm;`; it calls `localtime`, stores the result in `tm* epoch`, and probes the pointer.
- Key points/risks/study: depends on `sys/sdt.h` and an external CU providing the real `struct tm` definition; the key study note is the comment explaining prior bad lookup behavior; runtime-wise, `localtime(0)` passes a null pointer and would be invalid outside a controlled test context.
