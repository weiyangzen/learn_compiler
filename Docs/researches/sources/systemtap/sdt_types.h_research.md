# Research: sources/systemtap/sdt_types.h

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/sdt_types.h`
- Purpose: public SDT/uprobe ABI header defining magic probe type tags and packed entry layouts for user probe metadata formats.
- Important symbols: `UPROBE1_TYPE`, `UPROBE2_TYPE`, `UPROBE3_TYPE`; enum `stap_sdt_probe_type`; structs `stap_sdt_probe_entry_v1` and `stap_sdt_probe_entry_v2`.
- Dependencies/config: relies on fixed-width integer typedefs such as `__uint32_t` and `__uint64_t` being available from prior includes; no own include of `<stdint.h>`.
- Integration role: shared binary-layout contract between code that emits SDT note/probe records and code that parses them.
- Risks/study notes: layout is ABI-sensitive; field order and widths must remain stable; only v1 and v2 structs are defined even though `UPROBE3_TYPE` exists, so v3 handling must live elsewhere.
