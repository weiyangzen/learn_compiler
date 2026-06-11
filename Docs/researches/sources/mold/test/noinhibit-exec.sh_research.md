# Research: sources/mold/test/noinhibit-exec.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/noinhibit-exec.sh`
Purpose: validates `-noinhibit-exec` still produces output despite link errors. Important symbols/config: first failing shared link with `-require-defined=no-such-sym` emits error; second adds `-noinhibit-exec` and still writes output while reporting the error. Dependencies/integration: linker error policy/output inhibition. Risks/study notes: useful for build workflows wanting partial artifacts.
