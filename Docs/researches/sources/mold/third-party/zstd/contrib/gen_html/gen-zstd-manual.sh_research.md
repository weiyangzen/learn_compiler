# Research: sources/mold/third-party/zstd/contrib/gen_html/gen-zstd-manual.sh

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/gen_html/gen-zstd-manual.sh`
- **Purpose / configuration:** Shell wrapper around `gen_html` that extracts version numbers from `../../lib/zstd.h`, prints `ZSTD_VERSION=...`, and generates `./zstd_manual.html`.
- **Integration / risks / notes:** Simpler alternative to the Makefile target; useful for manual regeneration. Like the Makefile, it assumes stable `sed`-parsable version defines.
