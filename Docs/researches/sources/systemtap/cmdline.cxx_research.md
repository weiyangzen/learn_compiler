# Research: sources/systemtap/cmdline.cxx

Source group: `group-007646-ae73802c43ed`
Grouped report: `Docs/researches/groups/group-007646-ae73802c43ed_research.md`

## `sources/systemtap/cmdline.cxx`
- Purpose: defines the `stap_long_options[]` table used for `getopt_long` parsing of the shared `stap` command line.
- Important symbols/configuration:
  - `struct option stap_long_options[]` maps long option names to argument kinds and enum values declared in `cmdline.h`.
  - Visible option families include compile-server controls (`--use-server`, `--list-servers`, `--trust-servers`, `--use-http-server`, `--use-server-on-error`), runtime selection (`--runtime`, `--dyninst`, `--bpf`), resource limits, cache control, tempdir/sysroot/sysenv, monitor/interactive/example/language-server, and diagnostics dump flags.
  - Comments explicitly warn that new options must be reviewed for stap-client restrictions after `--client-options`.
- Dependencies:
  - Includes `<cstdlib>` and `cmdline.h`; relies on GNU/POSIX `getopt_long` data structures.
- Integration role:
  - Central registry for long-option spelling and arity; parser logic elsewhere depends on these enum IDs matching switch cases.
  - The presence of server-related options ties directly to the compile-server code in the NSS backend.
- Risks:
  - This table and the enum in `cmdline.h` must remain synchronized; any mismatch breaks parsing in non-obvious ways.
  - Options marked `optional_argument` can create ambiguous CLI behavior and require careful downstream parsing.
- Study notes:
  - When researching any CLI feature, start here to confirm canonical flag spelling and whether an argument is required/optional.
  - The comments imply a security boundary around client-allowed options; that policy likely lives in parser code not shown here.
