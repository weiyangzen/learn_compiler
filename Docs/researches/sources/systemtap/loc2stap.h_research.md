# Research: sources/systemtap/loc2stap.h

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/loc2stap.h`
**Purpose:** Declares the location model and translation context used by DWARF-to-SystemTap lowering. **Important symbols:** `location_type`, `location`, and `location_context` fields/methods, including persistent translation state such as rewritten target symbol copies, temporaries, generated globals/entry probes, and collected `location*` results. **Dependencies/integration:** Exposes the interface consumed by DWARF readers and translator callers; depends on `staptree.h` types and `libdw` data structures. **Risks/study notes:** The header makes clear that translation is stateful and side-effectful, not a pure converter; understanding field ownership and which vectors accumulate synthesized AST nodes is necessary before modifying behavior.
