# Research: sources/sysprof/src/sysprof-agent/org.gnome.Sysprof.Agent.xml

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-agent/org.gnome.Sysprof.Agent.xml`
- Purpose: D-Bus introspection schema for the agent control interface.
- Important symbols: methods `ForceExit` and `SendSignal(signum:int)`; signal `Log(message:string)`.
- Dependencies: consumed by `gdbus-codegen`, not hand-written bindings.
- Integration role: defines the IPC contract between controller and agent process.
- Risks: no explicit return values or richer error surface; callers must infer success from method completion or process state.
- Study notes: XML docs are brief but enough to generate strongly named C helpers like `ipc_agent_complete_send_signal()` and `ipc_agent_emit_log()`.
