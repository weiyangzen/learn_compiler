# Research: sources/mold/test/no-allow-shlib-undefined4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined4.sh`
Purpose: smoke test for mixed DSO graph where one shared library has unresolved refs satisfied by another, but the final executable itself links successfully without special flags. Important symbols/config: `libbar` needs `f1` from `libfoo`, `libbaz` also calls `f1`; executable calls `f2` and `f3`. Dependencies/integration: broader shared-link scenario baseline. Risks/study notes: no explicit assertions beyond successful link/run absence.
