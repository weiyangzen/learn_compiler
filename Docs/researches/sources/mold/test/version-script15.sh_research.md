# Research: sources/mold/test/version-script15.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script15.sh`
Purpose: tests negated character-class syntax (`[^...]` and `[!...]`) in version scripts. Important symbols/config: only certain names like `azZ`, `czZ`, `azZ_`, `czZ_` should export. Dependencies/integration: parser and glob matcher edge semantics. Risks/study notes: escaping `]` inside negated classes is explicitly exercised.
