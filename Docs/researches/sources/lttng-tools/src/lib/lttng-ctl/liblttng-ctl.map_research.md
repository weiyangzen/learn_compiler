# Research: sources/lttng-tools/src/lib/lttng-ctl/liblttng-ctl.map

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/liblttng-ctl.map`
- Purpose: linker version-script fragment hiding local C++ mangled symbols.
- Key symbols/config: `local: _Z*;`.
- Dependencies/integration: relevant to shared-library symbol export; complements `LTTNG_EXPORT` and deprecated-symbol preservation.
- Risks/study notes: only mangled `_Z*` names are forced local here; C symbols remain governed elsewhere, so ABI review must consider both this map and headers/export macros.
