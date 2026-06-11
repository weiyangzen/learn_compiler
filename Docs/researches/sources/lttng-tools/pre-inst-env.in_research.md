# Research: sources/lttng-tools/pre-inst-env.in

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/pre-inst-env.in`
Purpose: wrapper that runs tools from the build tree before installation. Symbols/config: exports `LTTNG_SESSION_CONFIG_XSD_PATH`, `LTTNG_CONSUMERD32_BIN`, `LTTNG_CONSUMERD64_BIN`, `LTTNG_SESSIOND_PATH`, `LTTNG_MANPATH`, `LTTNG_MAN_BIN_PATH`, and prepends build-tree bin/man paths. Depends on `realpath`, generated `@abs_top_*@` substitutions, and `man`. Integration role: developer/test harness for executing uninstalled binaries with the right runtime paths. Risks/study notes: assumes `realpath` exists and binds both 32-bit and 64-bit consumerd vars to the same binary path in this template.
