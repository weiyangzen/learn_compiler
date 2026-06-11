# Research: sources/mold/test/relro.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relro.sh`
Purpose: checks `-z relro` emits `GNU_RELRO`, both with lazy and now binding, while `-z norelro` omits it. Important symbols/config: hello-world executable trio. Dependencies/integration: standard hardening flag coverage. Risks/study notes: runtime behavior is trivial; metadata is the target.
