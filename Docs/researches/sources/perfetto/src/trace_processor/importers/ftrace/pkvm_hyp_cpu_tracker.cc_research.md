# Research: sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.cc`
- Purpose: groups pKVM/hypervisor ftrace events into per-CPU “hypervisor residency” slices and annotates those slices with reason-specific arguments.
- Important symbols: `IsPkvmHypervisorEvent` is a field-id classifier; `ParseHypEvent` dispatches enter/exit and various reason payloads; `ParseHypEnter/Exit` begin/end the `pkvm_hypervisor` slice, while `ParseHostHcall`, `ParseHostSmc`, `ParseHostMemAbort`, `ParseHostFfaCall`, `ParseIommuIdmap`, `ParsePsciMemProtect`, `ParseIommuIdmapComplete`, and `ParseVcuIllegalTrap` add typed args to the open slice.
- Dependencies/integration: depends on multiple pbzero schemas (`hyp`, `hypervisor`), `TrackTracker`, `SliceTracker`, and string interning for common arg names.
- Risks/study notes: comments acknowledge bad-event cases like duplicate enter/exit are not handled. Argument attachment assumes a matching open slice exists on the CPU track.
