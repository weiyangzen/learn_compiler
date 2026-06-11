# Research: sources/lttng-tools/src/bin/lttng/commands/list-common.hpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-common.hpp`
- Purpose: shared declarations and small helpers for `list` command implementations.
- Important symbols/configuration: `list_cmd_style`, `list_cmd_mem_usage_mode`, and `list_cmd_config` aggregate output/domain/filter options; inline helpers `get_cmdline_by_pid`, `handle_process_attr_status`, `is_agent_domain`, `is_ust_or_agent_domain`.
- Dependencies: tracker APIs, `nonstd::optional`, `lttng_process_attr_*` enums/statuses, `/proc/<pid>/cmdline` access, and utility allocation helpers.
- Integration role: common contract between list output backends and list command plumbing. `list_cmd_config` is the main cross-file configuration payload.
- Risks: `get_cmdline_by_pid()` treats `fread()` return as signed and compares `< 0`, which is ineffective since `fread` returns `size_t`; procfs reading is Linux-specific; helper is header-inline, so bugs replicate across translation units.
- Study notes: this header captures the “newer” list command architecture: parse once into `list_cmd_config`, then render via a chosen backend.
