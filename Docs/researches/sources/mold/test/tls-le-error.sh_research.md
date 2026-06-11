# Research: sources/mold/test/tls-le-error.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-le-error.sh`
Purpose: ensures local-exec TLS in a shared object is rejected. Important symbols/config: `foo` is static local-exec TLS in PIC object, shared link must fail with relocation/recompile-with-`-fPIC` message. Dependencies/integration: TLS model legality enforcement. Risks/study notes: negative ABI check.
