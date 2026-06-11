# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session.cpp`
Implements UST app-session construction/destruction, global app-session ID allocation, trace-class lookup, metadata push/close, and flush behavior. Important symbols are `owned_locked_trace_class`, `get_locked_trace_class()`, `push_metadata()`, `app_session::~app_session()`, `app_session::get_trace_class()`, `close_metadata()`, and `flush()`; dependencies include trace-class index, consumer IPC, app command socket, RCU, and the UST consumer metadata push path. Integration role: top-level owner of per-application UST channels and their linkage to shared trace-class metadata/consumer state. Risks/study notes: destructor sequencing is deliberate to avoid consumer/sessiond deadlocks around metadata; per-PID teardown removes channels from the trace class, while per-UID metadata closure is deferred; `consumer` refcount ownership is assumed to be pre-acquired by the caller.
