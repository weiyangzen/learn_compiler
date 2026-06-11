# Research: sources/mold/test/version-script6.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script6.sh`
Purpose: tests linking one versioned DSO into another versioned DSO with `--undefined-version`. Important symbols/config: `c.so` exports `foo@VER_X1` and `bar@VER_X2`, `f.so` defines `baz@@VER_Y2` and references the imported versions. Dependencies/integration: versioned imports preserved through secondary shared link. Risks/study notes: dense but practical multi-DSO versioning case.
