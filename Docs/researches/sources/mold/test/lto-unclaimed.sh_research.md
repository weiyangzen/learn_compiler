# Research: sources/mold/test/lto-unclaimed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-unclaimed.sh`
Purpose: ensures fake/unclaimed bitcode inside an archive does not trigger “not claimed by plugin” failure. Important symbols/config: archive contains `BC\xc0\xde` fake LLVM bitcode; link with real `main` under `-flto` should succeed. Dependencies/integration: robustness against nonparticipating archive members. Risks/study notes: explicitly targets noisy plugin diagnostics.
