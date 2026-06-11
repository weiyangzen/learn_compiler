# Research: sources/systemtap/stapdyn/mutatee.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/mutatee.cxx`
- Implements per-target-process instrumentation state and operations for the `stapdyn` runtime.
- `get_dwarf_registers()` builds a register snippet vector in architecture-specific DWARF order; the first entry is always `BPatch_originalAddressExpr`.
- `mutatee_freezer` is an RAII helper that temporarily stops a process when Dyninst requires a stopped target for one-time code injection or manipulation.
- `instrument_dynprobe_target()` is the core injector: resolves entry functions in the loaded stap DSO, maps file offsets to addresses/points, handles return probes, inserts snippets, and tracks SDT semaphores.
- Special handling exists for global/process/thread probes via `attached_probes` and `call_utrace_dynprobes()`, and for PowerPC/AArch64 via chunked partial-register calls.
- Lifecycle helpers manage fork inheritance, exec reset, snippet deletion, semaphore decrement, DSO loading, and target function invocation.
- Integration role: this is the concrete per-process executor under the higher-level `mutator`.
- Risks/study notes: architecture-specific register naming is compile-time gated and incomplete outside listed targets; several flows assume Dyninst APIs succeed silently; process.end handling is known imperfect and partly delegated back to `mutator`.
