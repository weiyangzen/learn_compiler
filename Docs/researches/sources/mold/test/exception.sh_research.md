# Research: sources/mold/test/exception.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/exception.sh`
Purpose: broad exception-handling smoke matrix across PIC/non-PIC, PIE/non-PIE, static/dynamic, GC, large code model, and stripped binaries. Important symbols/config: single throw/catch `main`; conditional builds `exe1`..`exe12` based on target support. Dependencies/integration: major end-to-end unwind/regression suite. Risks/study notes: many skips and environment sensitivities; failures can implicate relocations, EH frame headers, or runtime ABI glue.
