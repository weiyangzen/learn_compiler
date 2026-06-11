# Research: sources/lttng-tools/src/bin/lttng-relayd/ctf-trace.cpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/ctf-trace.cpp`
- Purpose: implements `ctf_trace` lifetime management, lookup/creation by subpath, teardown, and access to the trace’s viewer metadata stream.
- Important symbols: global `last_relay_ctf_trace_id` protected by `last_relay_ctf_trace_id_lock`; RCU teardown path `ctf_trace_release()` -> `ctf_trace_destroy()` -> `call_rcu()`; `ctf_trace_get_by_path_or_create()`, `ctf_trace_put()`, `ctf_trace_close()`.
- Dependencies/integration: tied to `relay_session` ownership (`session_get/put`), the session’s `ctf_traces_ht`, `relay_stream` close flow (`try_stream_close()`), and viewer-stream refcounting via `ctf_trace_get_viewer_metadata_stream()`.
- Risks/study notes: `ctf_trace_get_by_path_or_create()` does a lookup then creates/adds without a visible unique-insert primitive, so duplicate suppression appears to rely on external serialization not shown here; `ctf_trace_close()` assumes streams hold the only remaining refs; all teardown paths rely on correct RCU read-side discipline.
