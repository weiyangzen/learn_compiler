# Research: sources/perfetto/include/perfetto/ext/base/getopt_compat.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/getopt_compat.h`
Purpose: declares Perfetto’s minimal Windows `getopt`/`getopt_long` replacement. Important symbols: `option`, `optarg`, `optind`, `optopt`, `opterr`, `no_argument`, `required_argument`, plus `getopt` and `getopt_long`. Dependencies/integration: intended to be consumed indirectly via `base/getopt.h`, not directly. Risks/study: explicit limitations matter for CLI semantics: no `getopt_long_only`, no `optional_argument`, no argument reordering, and `option.flag`/`longindex` must be `nullptr`.
