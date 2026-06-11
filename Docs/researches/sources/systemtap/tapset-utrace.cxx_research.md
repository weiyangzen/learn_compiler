# Research: sources/systemtap/tapset-utrace.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-utrace.cxx`
- Purpose: implements process lifecycle and syscall probes using either kernel utrace/task-finder integration or dyninst/stapdyn for usermode runtime.
- Important symbols/config:
  - Supported forms: `process(...).begin/end`, `.thread.begin/end`, `.syscall`, `.syscall.return`.
  - `utrace_derived_probe_flags` encodes semantic kind.
  - `utrace_var_expanding_visitor` handles `$argN`, `$$parms`, `$syscall`, `$return`; syscall-return probes synthesize cache machinery and a paired entry probe to preserve values across entry/return.
  - `utrace_derived_probe` rewrites its sole location into a canonical reverse-engineered form after expansion.
- Dependencies:
  - Kernel mode: task finder, utrace APIs, generated helper code, process-owner privilege assertions.
  - Usermode runtime: dynprobe aggregation via `tapset-dynprobe.h`.
  - Translator machinery for synthetic probes, globals, inserted blocks, and symbol rewriting.
- Integration role:
  - Kernel backend emits `stap_utrace_probe` records, task-finder callbacks, and optional utrace engine ops for syscall entry/exit.
  - Dyninst backend contributes probe definitions to the shared dynprobe tables and emits `enter_dyninst_utrace_probe()`.
  - Unprivileged safety differs for `process.end`: it skips owner assertions because setuid/ownership transitions can still trigger valid end events.
- Risks:
  - The return-probe target-variable cache logic is complex: it creates globals, prepended statements, and an auxiliary probe; correctness depends on thread-id indexing and symmetric entry/return firing.
  - Dyninst backend explicitly does not support syscall probes here.
  - Large split between kernel and usermode code paths raises maintenance cost.
- Study notes:
  - Read the variable expander first; it explains why syscall return probes need extra synthesized state.
  - Then follow `emit_module_linux_decls()` vs `emit_module_dyninst_decls()` to see how one semantic probe family maps to two runtimes.
