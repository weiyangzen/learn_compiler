# Research: sources/lttng-modules/include/wrapper/kallsyms.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/kallsyms.h`
Compatibility layer around symbol lookup, including special handling for ARM Thumb function pointers and PPC64 ABI constraints. It exposes `wrapper_kallsyms_lookup_name`, `kallsyms_lookup_funcptr`, and `kallsyms_lookup_dataptr`.
Important configuration is the hard requirement for `CONFIG_KALLSYMS_ALL` on PPC64 ABIv1. Integration role is broad because many wrappers dynamically fetch unexported kernel symbols. Risks are runtime lookup failure and architecture-specific callable-address adjustments.
