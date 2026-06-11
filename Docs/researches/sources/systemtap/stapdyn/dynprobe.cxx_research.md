# Research: sources/systemtap/stapdyn/dynprobe.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/dynprobe.cxx`
- Purpose: loads Dyninst probe metadata exported by a compiled stap module and converts it into in-memory `dynprobe_target` / `dynprobe_location` structures.
- Core routine is `find_dynprobes(void* module, vector<dynprobe_target>& targets)`, which resolves `stp_dyninst_*` symbols from the module with `set_dlsym`.
- It treats `stp_dyninst_target_count` as the capability probe: if absent, the module is considered to have no Dyninst uprobes.
- Optional compatibility path: `stp_dyninst_probe_flags` is probed non-fatally for post-2.0 modules; missing flags default to `0`.
- `dynprobe_location::validate()` rejects unknown flag bits using `STAPDYN_PROBE_ALL_FLAGS`; `return_p` is derived from `STAPDYN_PROBE_FLAG_RETURN`.
- Integration role: this is the bridge between runtime module ABI (`../runtime/dyninst/stapdyn.h`) and the mutator/mutatee instrumentation logic.
- Risks/study notes: invalid probe target indices are silently skipped; partially missing symbol sets turn into runtime errors; probe paths may be `NULL` and are normalized to empty strings, which later drives “global target” handling.
