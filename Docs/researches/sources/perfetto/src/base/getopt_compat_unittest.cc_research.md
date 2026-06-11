# Research: sources/perfetto/src/base/getopt_compat_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/getopt_compat_unittest.cc`
- Purpose: verifies `getopt_compat` behavior directly on Windows and against system `getopt` on non-Windows platforms.
- Important symbols: typed harness over `OurGetopt` and `SystemGetopt`; tests for short, long, mixed options, silent-error mode, and GNU-style positional permutation.
- Dependencies/integration/risks/study notes: this is the best spec for intended parser behavior, especially subtle cases like embedded short-option arguments and `--` handling. It also shows the portability reset differences (`optind`, `optreset`) the implementation must match.
