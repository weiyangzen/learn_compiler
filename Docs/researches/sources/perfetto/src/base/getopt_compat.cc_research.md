# Research: sources/perfetto/src/base/getopt_compat.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/getopt_compat.cc`
- Purpose: portable implementation of `getopt`/`getopt_long` with short-option chains, long options, required arguments, and GNU-style positional permutation.
- Important symbols: global state `optarg`, `optind`, `optopt`, `opterr`; internal `nextchar`; helpers `LookupLongOpt`, `LookupShortOpt`, `TokenConsumesNextArg`, `ParseOpts`; public `getopt_long` and `getopt`.
- Dependencies/integration/risks/study notes: API is intentionally stateful and non-reentrant, matching libc patterns. Supported long-option surface is narrower than GNU `getopt_long` (`flag` must be `nullptr`, only `no_argument`/`required_argument` are accepted), and parsing mutates `argv` in place during permutation.
