# Research: sources/systemtap/tapset-dynprobe.h

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-dynprobe.h`
- Purpose: header declaring the dynprobe aggregation API used by tapsets that need dyninst/stapdyn user-space instrumentation output.
- Important symbols/config:
  - Declares `enable_dynprobes`, `dynprobe_add_uprobe`, `dynprobe_add_utrace_path`, `dynprobe_add_utrace_pid`, and `dynprobe_add`.
  - Uses `systemtap_session`, `std::string`, and `Dwarf_Addr` types from surrounding headers.
- Dependencies:
  - Intended to be included by tapset builders; the actual implementation here exists for all functions except `dynprobe_add`, which is only declared in this subset.
- Integration role:
  - Narrow interface layer between concrete tapsets and the shared dynprobe code generator.
- Risks:
  - Declaration of `dynprobe_add(...)` has no matching implementation in the provided subset; either it exists elsewhere or is stale API surface.
- Study notes:
  - Compare this header against `tapset-dynprobe.cxx`: the used entry points are the specialized `dynprobe_add_*` functions.
