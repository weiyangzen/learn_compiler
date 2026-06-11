# Research: sources/mold/test/z-cet-report.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-cet-report.sh`
Purpose: checks `-z cet-report=warning|error` diagnostics for missing x86 CET GNU properties. Important symbols/config: bare `main` assembler object lacks IBT/SHSTK notes; warning mode logs both missing properties, error mode fails. Dependencies/integration: security-note validation. Risks/study notes: x86-specific hardening feature.
