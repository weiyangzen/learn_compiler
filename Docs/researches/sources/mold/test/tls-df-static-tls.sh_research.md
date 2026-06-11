# Research: sources/mold/test/tls-df-static-tls.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-df-static-tls.sh`
Purpose: verifies DSOs using `initial-exec` TLS get the `STATIC_TLS` dynamic flag, regardless of relaxation. Important symbols/config: shared object from `bar()` reading static TLS `foo`; both relaxed and non-relaxed links inspected. Dependencies/integration: DSO TLS model metadata. Risks/study notes: runtime not exercised; this is about loader requirements.
