# Research: sources/pkg-config/glib/glib/gmessages.c

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmessages.c`
- Implements GLib’s logging/message subsystem: log domains and handlers, fatal-mask policy, default formatting/output, test-message expectations, and `g_print`/`g_printerr`.
- Important symbols: internal domain/handler lists (`GLogDomain`, `GLogHandler`), `g_log{,v}`, `g_log_set_handler/remove_handler`, `g_log_set_{always_,}fatal`, `g_log_default_handler`, `_g_log_fallback_handler`, `g_test_expect_message`, and print handler setters.
- Dependencies span much of core GLib: charset conversion, environment lookup, strings, patterns, threads/private storage, formatting helpers, test utilities, and platform-specific Windows behavior. Locking uses `g_messages_lock`; recursion depth is tracked with thread-local `GPrivate`.
- Integration role: this is the process-wide dispatch and formatting layer behind public macros such as `g_error`, `g_warning`, `g_message`, `g_debug`, and the `g_return_*` diagnostics declared in `gmessages.h`.
- Risks: global handler/domain state is mutable and process-wide; misconfigured handlers can affect unrelated code. Fatal handling is subtle: recursion switches to `_g_log_fallback_handler`, test fatal handlers can suppress some non-error aborts, and Windows has special “keep fatal message” buffering.
- Study notes: `g_logv()` is the center of control flow. It formats once, checks expected test messages, resolves the effective handler and fatal mask under lock, invokes the handler outside the lock, and then performs fatal termination logic. `g_log_default_handler()` filters `INFO`/`DEBUG` using `G_MESSAGES_DEBUG` and prefixes selected levels using `g_log_msg_prefix`.
