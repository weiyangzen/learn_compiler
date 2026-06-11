# Research: sources/mold/test/mold-wrapper2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/mold-wrapper2.sh`
Purpose: checks `./mold -run` arranges `LD_PRELOAD` to include `mold-wrapper.so`. Important symbols/config: `bash -c 'echo $LD_PRELOAD'` output must mention wrapper. Dependencies/integration: command-runner path for wrapper deployment. Risks/study notes: minimal metadata smoke test compared with full `mold-wrapper.sh`.
