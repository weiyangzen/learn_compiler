# Research: sources/systemtap/staprun/run-staprun.in

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/run-staprun.in`
Purpose: developer/helper launcher that resolves source/build paths, optionally injects private elfutils libraries, and re-execs `staprun` through `sudo`.

Important symbols/configuration:
- Sets:
  - `SYSTEMTAP_STAPIO`
  - `SYSTEMTAP_STAPRUN`
  - `SYSTEMTAP_RUNTIME`
  - `SYSTEMTAP_REAL_UID`
  - `SYSTEMTAP_REAL_GID`
- Preserves `LD_LIBRARY_PATH`, `PATH`, `HOME` when invoking `sudo -P`.

Dependencies:
- `sudo`, shell, optional locally built `lib-elfutils`.
- Build-tree binaries `staprun` and `stapio`.

Integration role:
- Convenience wrapper for running from the build tree instead of installed locations.

Risks:
- Explicitly forwards `LD_LIBRARY_PATH` into `sudo`, which is powerful and potentially unsafe; the script comment acknowledges this.
- Depends on environment cleanliness and user privilege model.

Study notes:
- This file is about development/runtime wiring, not the production installed privilege path.
