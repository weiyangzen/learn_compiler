# Research: sources/systemtap/m4/lib-prefix.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/lib-prefix.m4`
Purpose: prefix-handling helpers add include/lib search paths based on installation prefixes and multilib layout. Important symbols: `AC_LIB_PREFIX`, `AC_LIB_PREPARE_PREFIX`, `AC_LIB_WITH_FINAL_PREFIX`, `AC_LIB_PREPARE_MULTILIB`, `acl_libdirstem`. Dependencies: compiler search-dir output, host OS rules, Autoconf variables `prefix`/`exec_prefix`. Integration role: shared utility for later library probes to honor user prefixes and 64-bit libdir conventions. Risks/study notes: multilib inference relies on compiler search paths and Solaris-specific heuristics; misdetection shifts all downstream library lookups.
