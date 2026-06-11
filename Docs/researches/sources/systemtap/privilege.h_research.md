# Research: sources/systemtap/privilege.h

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/privilege.h`
- Purpose: defines the stable privilege bitmask ABI and C/C++ callable privilege helpers.
- Important symbols/configuration: `privilege_t` enum values (`pr_none`, `pr_unknown`, `pr_stapusr`, `pr_stapsys`, `pr_stapdev`), predefined masks (`pr_privileged`, `pr_all`), and `STAP_PRIVILEGE_SECTION`.
- Dependencies: none beyond C/C++ linkage wrappers.
- Integration role: shared contract for embedding required privilege level into generated modules and for querying current credentials.
- Risks: comments explicitly say values must never change because generated modules encode them; any reorder/reuse is ABI-breaking.
- Study notes: `pr_unknown` is a real bit value, not just sentinel state, so callers must distinguish it from actual privilege sets.
