# Research: sources/perfetto/src/trace_redaction/redact_process_events.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_process_events.cc`
- Purpose: transforms `TracePacket.ftrace_events`, selectively preserving or rewriting process-related ftrace payloads while copying unrelated packet fields through unchanged.
- Key flow: `Transform` validates `Context.timeline`, `Context.package_uid`, and packet bytes; `OnFtraceEvents` iterates bundle events with shared CPU and a reusable `shared_comm`; `OnFtraceEvent` dispatches to handlers for `sched_process_free`, `task_newtask`, `task_rename`, `print`, `suspend_resume`, and `sched_blocked_reason`.
- Redaction behavior: `OnProcessFree` and `OnNewTask` require full required-field presence, gate on `filter_->Includes(context, ts, pid)`, then call `modifier_->Modify(context, ts, cpu, &pid, shared_comm)` before serializing. `OnProcessRename` uses task-level pid if present, otherwise outer event pid, redacts both old/new comm strings separately, and intentionally omits task-level pid from output. `OnPrint` only filters, never modifies. `OnSuspendResume` hardcodes a 3-item action allowlist before applying the pid filter. `OnSchedBlockedReason` filters using inner `sched_blocked_reason.pid()` rather than outer event pid.
- Dependencies/integration: depends on `PidCommModifier`, `PidFilter`, `ProcessThreadTimeline` semantics, `proto_util::AppendField`, and pbzero decoders for ftrace/power/sched/task protos. It is used in `TraceRedactor` twice: once for comm clearing and once during thread merging.
- Risks/study notes: event shells are preserved even when inner payloads are dropped, so downstream cleanup relies on `DropEmptyFtraceEvents`; rename pid compatibility is tied to bug comment `b/407810213`; suspend allowlist is intentionally not context-driven yet; several validation errors assume upstream `VerifyIntegrity` has already enforced timestamp/pid presence on outer ftrace events.
