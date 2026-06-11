# Research: sources/systemtap/buildrun.h

Source group: `group-007645-5248e495df79`
Grouped report: `Docs/researches/groups/group-007645-5248e495df79_research.md`

## `sources/systemtap/buildrun.h`
- Purpose: public declarations for build/run orchestration helpers.
- Important symbols:
  - `compile_pass`, `uprobes_pass`
  - `make_run_command`
  - `make_tracequeries`
  - `make_typequery`
- Dependencies:
  - Includes `elaborate.h`, likely for shared type declarations used by callers.
- Integration role:
  - Defines the small API surface used by other passes to compile translated output, build helper modules, and construct runtime launcher commands.
- Risks:
  - The API exposes behavior through `systemtap_session&` side effects rather than explicit result objects; callers need session state to be prepared correctly.
- Study notes:
  - This header is straightforward; the implementation complexity is entirely in `buildrun.cxx`.
