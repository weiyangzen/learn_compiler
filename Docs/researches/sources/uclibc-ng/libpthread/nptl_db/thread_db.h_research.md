# Research: sources/uclibc-ng/libpthread/nptl_db/thread_db.h

## Purpose

`thread_db.h` is the public debugger-facing interface for uClibc-ng's libthread_db implementation.

## Important APIs/Data Structures

It defines `td_err_e`, `td_thr_state_e`, `td_thr_type_e`, opaque `td_thragent_t`, `td_thrhandle_t`, event masks and macros, `td_event_e`, `td_notify_t`, `td_event_msg_t`, `td_eventbuf_t`, `td_thrinfo_t`, callback typedefs, and exported `td_*` function prototypes.

## Control Flow

There is no runtime control flow. The header defines ABI types and inline-style event-mask macros that callers use before invoking libthread_db functions.

## Dependencies

It depends on `pthread.h`, `stdint.h`, `sys/types.h`, and `sys/procfs.h` for pthread IDs and register-set related types.

## Integration Points

Debuggers include this header to interact with `libthread_db.so`, and the implementation files include it through `thread_dbP.h` to stay ABI-compatible.

## Risks

Changing enum values, structure layouts, or event-mask size breaks debugger ABI. The `TD_EVENTSIZE == 2` assumption is hard-coded in `td_eventisempty`.

## Test/Build Signals

Signals are ABI compatibility with debugger builds, successful compilation of all listed `td_*` implementations, and event-mask macro tests.
