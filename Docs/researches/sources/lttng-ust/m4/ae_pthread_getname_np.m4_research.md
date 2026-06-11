# Research: sources/lttng-ust/m4/ae_pthread_getname_np.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ae_pthread_getname_np.m4`
Purpose: configure probe for platform-specific `pthread_getname_np` spellings/signatures. It requires `AX_PTHREAD`, temporarily injects `PTHREAD_CFLAGS`/`PTHREAD_LIBS`, and defines one of `HAVE_PTHREAD_GETNAME_NP_WITH_TID`, `...WITHOUT_TID`, or `HAVE_PTHREAD_GET_NAME_NP_WITH_TID` via link tests. Integration role is to feed `src/common/compat/pthread.h` with the right compile-time dispatch. Risk: it is signature-detection only; semantic differences like max length or return conventions are handled later in the compatibility wrapper.
