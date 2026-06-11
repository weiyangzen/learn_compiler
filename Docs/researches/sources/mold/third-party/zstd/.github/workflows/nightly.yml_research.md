# Research: sources/mold/third-party/zstd/.github/workflows/nightly.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/nightly.yml`
- **Purpose / configuration:** Scheduled/push nightly workflow running a basic regression setup: build `programs/zstd`, then `make -C tests/regression test`. The file also preserves a large commented list of longer tests once used or considered for nightly.
- **Integration / risks / notes:** Acts as a lightweight background regression signal for `dev`/`release`. The commented block is useful research context because it shows historical/optional validation areas. Risk is that current nightly coverage is much thinner than the comments suggest.
