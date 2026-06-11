# Research: sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-events.hpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-events.hpp`
- Purpose: public declaration of the notification thread’s event handlers.
- Interface surface: command queue processing, client connect/disconnect/disconnect-all, trigger unregister-all, tracer event source death handling, client socket in/out handlers, channel sample handling, and tracer event notification handling.
- Integration role: this is the dispatch API that the notification thread loop uses to route poll events and teardown operations into the implementation in `notification-thread-events.cpp`.
- Behavioral contract: the file-level comment states handlers should return an error only when the thread should stop, which explains why many recoverable conditions in the implementation log and continue.
- Dependencies: only exposes `notification_thread_state`, `notification_thread_handle`, and `lttng_domain_type`; all internal hashtable/list details stay hidden in the `.cpp`.
- Study notes: use this header as the top-level menu for the much larger `.cpp`; each declaration corresponds to one major event source in the poll loop.
