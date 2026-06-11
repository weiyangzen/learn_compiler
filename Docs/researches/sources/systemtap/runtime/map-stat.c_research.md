# Research: sources/systemtap/runtime/map-stat.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/map-stat.c`
- Map-side helpers for statistical values and histograms.
- Implements histogram printing and constructors for plain stats, log histograms, and linear histograms, for both regular maps and per-CPU pmaps.
- Extends node size to hold histogram buckets and initializes `map->hist` metadata (`type`, `start`, `stop`, `interval`, `buckets`) for each map or per-CPU aggregate member.
- Integration role: companion layer under `map.c` / `map-gen.c` for `STAT`-valued maps.
- Study note: pmap constructors eagerly propagate histogram configuration to every per-CPU map plus the aggregate map.
