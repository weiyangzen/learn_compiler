# Research: sources/systemtap/cmdline.h

Source group: `group-007646-ae73802c43ed`
Grouped report: `Docs/researches/groups/group-007646-ae73802c43ed_research.md`

## `sources/systemtap/cmdline.h`
- Purpose: declares command-line parsing constants shared across the program.
- Important symbols/configuration:
  - Anonymous `enum` assigns numeric IDs starting at `256` for all long-only options so they do not collide with single-byte short-option returns from `getopt_long`.
  - `STAP_SHORT_OPTIONS` defines the accepted short-option string for traditional parsing.
  - `extern struct option stap_long_options[];` links this header to the option table in `cmdline.cxx`.
- Dependencies:
  - Includes `<getopt.h>` within `extern "C"` for C linkage compatibility.
- Integration role:
  - Serves as the canonical ABI between option-table definition and parser implementation: enum values, short-option string, and long-option array declaration must all align.
- Risks:
  - Reordering or inserting enum values changes numeric IDs; parser switch statements elsewhere must be updated in lockstep.
  - Short-option string maintenance is manual; omissions or duplicates can silently alter CLI behavior.
- Study notes:
  - This file is the source of truth for parser token IDs; use it with `cmdline.cxx` as a pair.
  - The repeated warning about `--client-options` suggests some long options are intentionally restricted in remote/client contexts.
