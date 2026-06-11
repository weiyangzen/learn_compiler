# Research: sources/mold/test/mold-wrapper.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/mold-wrapper.sh`
Purpose: tests `mold-wrapper.so` LD_PRELOAD interception of various `exec*` calls targeting `/usr/bin/ld`. Important symbols/config: helper shell script echoes argv/env; C test program invokes `execl`, `execlp`, `execle`, `execv`, `execvp`, `execvpe`; environment variable `MOLD_PATH` selects replacement. Dependencies/integration: wrapper library integration and process-spawning hooks. Risks/study notes: skips ASAN/TSAN-related environments because LD_PRELOAD interception conflicts with them.
