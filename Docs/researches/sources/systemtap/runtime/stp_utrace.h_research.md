# Research: sources/systemtap/runtime/stp_utrace.h

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/stp_utrace.h`
- Purpose: local utrace API definition used by the runtime, describing events, engine callbacks, attach flags, and resume semantics.
- Important symbols/config:
  - Event bit model: `enum utrace_events`, `UTRACE_EVENT(type)`, `UTRACE_EVENT_SYSCALL`, `_UTRACE_DEATH_EVENTS`.
  - Engine object: `struct utrace_engine` with `kref`, `release`, list linkage, `ops`, `data`, `flags`.
  - Callback ABI: `struct utrace_engine_ops` for quiesce/clone/exec/syscall entry/exit/death/reap/release.
  - Attach flags: `UTRACE_ATTACH_MATCH_*`, `UTRACE_ATTACH_CREATE`, `UTRACE_ATTACH_EXCLUSIVE`.
  - Resume semantics: `enum utrace_resume_action`, `UTRACE_RESUME_BITS`, `UTRACE_RESUME_MASK`, `utrace_resume_action()`.
  - API version pin: `UTRACE_API_VERSION 20110727`.
- Dependencies: Linux `list.h`, `kref.h`, `sched.h`, `binfmts.h`; implementation lives in [`stp_utrace.c`](sources/systemtap/runtime/stp_utrace.c).
- Integration role: serves as the contract between tracing engines and the runtime dispatch layer; the detailed kerneldoc explains callback ordering and what each return value means.
- Risks:
  - Interface is subtle: callbacks compose by “smallest resume action wins”, and only some actions are meaningful for some events.
  - Header declares functions as `static`, so it is intended for direct inclusion into a specific runtime compilation model, not as a normal external ABI.
- Study notes: the long callback comments are essential; they explain why `QUIESCE`, `DEATH`, `REAP`, and repeated syscall-entry callbacks exist.
