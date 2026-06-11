# Research: sources/mold/third-party/zstd/contrib/diagnose_corruption/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/diagnose_corruption/Makefile`
- **Purpose / configuration:** Builds `check_flipped_bits` against `../../lib/libzstd.a` with strict warning flags and direct include paths into zstd internals. `all` defaults to the tool; `clean` removes the binary.
- **Integration / risks / notes:** Small contrib harness for corruption diagnosis, not part of default library/program builds except via top-level `contrib`. Risk is tight coupling to in-tree layout and static library availability.
