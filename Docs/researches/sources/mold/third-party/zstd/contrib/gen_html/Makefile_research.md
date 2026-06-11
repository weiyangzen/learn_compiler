# Research: sources/mold/third-party/zstd/contrib/gen_html/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/gen_html/Makefile`
- **Purpose / configuration:** Builds `gen_html` and uses it to regenerate `../../doc/zstd_manual.html` from `../../lib/zstd.h`. Extracts version components from macros in `zstd.h` via `sed`.
- **Integration / risks / notes:** Documentation-generation helper tied directly to public header structure. ABI relevance is indirect: the generated manual reflects public API declarations and comments. Risk is fragility if header macro formatting changes.
