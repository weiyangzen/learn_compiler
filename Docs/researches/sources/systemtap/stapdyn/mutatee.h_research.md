# Research: sources/systemtap/stapdyn/mutatee.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/mutatee.h`
- Declares the `mutatee` class, representing one attached or created target process plus all instrumentation state for it.
- Key members: `BPatch_process*`, injected `stap_dso`, cached register snippets, active snippet handles, semaphore variables, and remembered utrace/global probes.
- Public API covers DSO load/unload, probe instrumentation at object or process scope, fork/exec cleanup, target-side function invocation, signal/stop/continue/terminate controls, and callback handlers.
- Private helpers separate semaphore updates and utrace/global-probe logic from normal object-path instrumentation.
- Integration role: used by `mutator` as the unit of process tracking, especially across forked children.
- Study note: copy/assignment are declared but not implemented, so instances are intentionally noncopyable and expected to live behind `shared_ptr`.
