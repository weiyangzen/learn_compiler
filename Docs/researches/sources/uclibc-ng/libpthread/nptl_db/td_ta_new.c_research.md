# Research: sources/uclibc-ng/libpthread/nptl_db/td_ta_new.c

## Purpose

`td_ta_new.c` attaches libthread_db to a target process and creates a thread-agent descriptor.

## Important APIs/Data Structures

Important APIs/data structures are `td_ta_new`, `LIST_HEAD(__td_agent_list)`, `td_thragent_t`, `nptl_version`, and the `VERSION` string from `version.h`.

## Control Flow

The function looks up `nptl_version` in the inferior libpthread, reads it with `ps_pdread`, compares it to `VERSION`, allocates a zeroed `td_thragent_t`, stores the process handle, links the agent onto `__td_agent_list`, and returns it through `*ta`.

## Dependencies

It depends on `thread_dbP.h`, `version.h`, `td_lookup`, `ps_pdread`, `calloc`, and list helpers.

## Integration Points

Every other thread-agent API relies on agents created here, and `ta_ok` validates pointers by checking this global list.

## Risks

Version mismatch returns `TD_VERSION`; missing `nptl_version` returns `TD_NOLIBTHREAD`. The global agent list is simple and not optimized for heavy concurrent attach/detach.

## Test/Build Signals

Tests should attach to a matching threaded inferior, reject a non-pthread process, reject a version mismatch, and confirm `td_ta_delete` removes the agent.
