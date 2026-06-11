# Research: sources/mold/test/protected-dynsym.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/protected-dynsym.sh`
Purpose: ensures protected symbols remain visible in symbol tables even after `-strip-all`, for both common and non-common definitions. Important symbols/config: protected `foo` in shared libraries `c.so` and `e.so`; `readelf --symbols` must still show `PROTECTED foo`. Dependencies/integration: stripping must preserve dynsym ABI info. Risks/study notes: covers both `-fcommon` and `-fno-common` storage classes.
